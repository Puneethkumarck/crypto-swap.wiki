# P2 Deposit intake

**Concern:** BitGo sends a webhook for each confirmation count it was asked for, to any custody-service instance, and may send one again. A live report and a drop of the same transfer can arrive together. The webhook body is only a hint.

**Initiator:** BitGo's transfer webhook. **Depends on:** P6 (the reconciliation job keeps the webhooks registered), P7 (the pool row lock). **Feeds:** P3 (deposit and drop notifications; send confirmations as transfer results), P4 (Postings of deposits no Exchange holds, through Unassigned Deposits).

## Level 2

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  BG["BitGo<br/>[External system]"]:::external
  ING["Ingress<br/>[Container: platform]"]:::infra

  subgraph CUC["custody-service [Container: Spring Boot]"]
    WH["Webhook delivery<br/>[Processing unit: HTTP request]<br/>BitGo Webhook Receiver, Deposit Tracker"]:::component
    CREL["Custody Outbox relay<br/>[Processing unit: Namastack poller, every 2 s]"]:::component
    TPOOL[("deposit_address_pool<br/>[Store: table, row lock per Asset]")]:::store
    TDA[("deposit_address<br/>[Store: table]")]:::store
    TDEP[("deposit<br/>[Store: table, unique transfer and address]")]:::store
    TTR[("transfer<br/>[Store: table]")]:::store
    TCO[("custody_outbox_record<br/>[Store: table]")]:::store
  end

  KDN[("custody.deposit-notifications.v1<br/>[Topic]")]:::store
  KDD[("custody.deposit-dropped-notifications.v1<br/>[Topic]")]:::store
  KTR[("custody.transfer-results.v1<br/>[Topic]")]:::store

  subgraph EXC["exchange-service [Container: Spring Boot]"]
    DC["Deposit consumers<br/>[Processing unit: Kafka consumer group exchange-service]<br/>depositNotification, depositDropped"]:::component
    DLC["Dead-letter consumer<br/>[Processing unit: Kafka consumer group exchange-service-dead-letters]"]:::component
    TEXD[("exchange_extra_deposit<br/>[Store: table]")]:::store
    TUN[("exchange_unassigned_deposit<br/>[Store: table]")]:::store
  end

  TMP["Temporal<br/>[Container: workflow engine]<br/>Exchange Workflow, ID = Exchange ID"]:::infra
  P3["P3 Exchange lifecycle<br/>[Data pipeline]"]:::container

  BG -- "Transfer hint, signed [HTTPS]" --> ING
  ING -- "/webhooks/bitgo/transfers [HTTP]" --> WH
  WH -- "Fetch transfer [HTTPS]" --> BG
  WH -- "Lock pools, sorted by Asset" --> TPOOL
  WH -- "Holder of the address" --> TDA
  WH -- "New deposit, more confirmations, drop" --> TDEP
  WH -- "Send confirmed" --> TTR
  WH -- "Events, same transaction" --> TCO
  CREL -- "Poll NEW records" --> TCO
  CREL -- "DepositNotification [Kafka]" --> KDN
  CREL -- "DepositDroppedNotification [Kafka]" --> KDD
  CREL -- "TransferSettledEvent [Kafka]" --> KTR
  KDN -- "One record per poll" --> DC
  KDD -- "One record per poll" --> DC
  DC -- "Later deposit record" --> TEXD
  DC -- "Deposit no Exchange holds" --> TUN
  DC -- "depositSeen, depositDropped [Temporal signal]" --> TMP
  DC -- "After 5 attempts [Kafka -dlq]" --> DLC
  KTR -- "Transfer results" --> P3
```

| Shape / style | Meaning |
|---|---|
| Teal rectangle, `[Processing unit: ...]` | Something triggered on its own |
| Green cylinder | Data collection: `[Store: table]` or `[Topic]` |
| Amber | Platform runtime |
| Dashed border | External system |
| Edge label | The data element, and the transport when it leaves the container |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Webhook delivery | `POST /webhooks/bitgo/transfers` from BitGo, at 0 confirmations and at each Asset's required count (P6 registers them) | Yes: several hints for one transfer, any redelivery, any instance | A deposit is attributed to the Exchange that holds its address at that moment; a drop must not be lost to a live report of the same transfer | The `deposit_address_pool` row of each Asset involved, taken with a pessimistic write lock in Asset order (`@Lock(PESSIMISTIC_WRITE)` on `DepositAddressPoolJpaRepository.lockByAsset`, called by `DepositCommandHandler.lockPools`); a drop names no Asset, so it locks every pool. The outbox key is the Exchange ID, or the Deposit Address when no Exchange holds it (`DepositNotified.key()`) | The signature is checked and the transfer fetched from BitGo outside the transaction (`TransferNoticeService.receive`). Then one `READ_COMMITTED` transaction locks the pools, writes `deposit` and the outbox record. The 200 answer follows the commit; any failure answers an error, and the hint then depends on BitGo sending it again (not documented in the repo) | `deposit` is unique by transfer and address and has `@Version`. A known deposit publishes again only when it gained confirmations (`confirmedFurther`); a dropped one is never reported live again. Locks are taken before the first read (learnings #76). Shared state: MySQL |
| Send confirmation (same request) | A webhook for a send out of our wallet or the holding wallet | Yes, as above | A send completes once, when it confirms on chain | Transfer public ID, carried as BitGo's `sequenceId`; outbox key from `Transfer.key()` | The transfer's completion and its `TransferSettledEvent` commit together (`TransferCommandHandler.report`) | A transfer already completed is logged and left as it is (`report`). Shared state: MySQL |
| Custody Outbox relay | Namastack fixed poll every 2 s, 20 records a batch (`application.yml` `namastack.outbox`) | One instance per outbox partition; 256 partitions spread over live instances (`custody_outbox_instance`, `custody_outbox_partition`) | Per key, in insertion order; stop at the first record that did not complete | Record key: Exchange ID or Deposit Address | A record is marked completed after the synchronous Kafka send returns | Up to 5 retries, 1 s doubling to 1 min with jitter, then FAILED, logged and counted (`CustodyOutboxHandler.onRetriesExhausted`). A FAILED record is never sent and keeps `completed_at` empty, so every later record of its key waits behind it (README, Give-up differs by service) |
| Deposit consumers (exchange-service) | Records on `custody.deposit-notifications.v1` and `custody.deposit-dropped-notifications.v1`, group `exchange-service` | One consumer thread per binding per instance; a partition is read by one instance at a time | One Exchange's notifications in order (same key, same partition) | Kafka record key: Exchange ID, or Deposit Address for money no Exchange holds | The offset commits after the handler returns. The handler first records a later deposit in its own transaction (`ExchangeCommandHandler.recordLaterDeposit`), then signals the Workflow (`DepositNotifiedHandler`) | 5 attempts, waits 1, 3, 9, 27 s, so a notification that races the Workflow's start is applied once the relay starts it (`ExchangeWorkflowNotStartedException` is retried). A signal to a closed Workflow is dropped and logged. `exchange_extra_deposit` is unique by Exchange and transfer; `exchange_unassigned_deposit` by transfer and address. The Workflow ignores a deposit report it has already applied. One record per poll; `max.poll.interval.ms` 15 min covers Temporal client retries |
| Dead-letter consumer | Records on every consumed topic's `-dlq`, group `exchange-service-dead-letters` | One thread per instance | None | n/a: it only logs | Offset after the log line | Logs and counts `messaging.dlq.messages`; nothing to repeat |

## Narrative

The webhook is a hint. custody-service checks its signature, fetches the transfer from BitGo, and only then opens a short transaction. The transaction locks the pool row of each Asset the transfer credits, in a fixed order, before it reads anything. Reservations and releases of Deposit Addresses (P7) take the same row lock, so a deposit is always attributed to the Exchange that held the address when the deposit was recorded, and a release cannot free the address in the middle.

BitGo sends a hint at 0 confirmations and another at the required count, and may send a hint again. So one transfer is processed several times, maybe on several instances at once. The unique key on `deposit` and the pool lock make each delivery see the last one's commit. Only a change, first sight, more confirmations or a drop, writes an outbox record.

The record's key is the Exchange ID, so all of one Exchange's deposit events reach one partition in order. A deposit to an address no Exchange holds is keyed by the address instead. exchange-service reads each partition one record at a time. A notification can arrive before the outbox relay has started the Exchange's Workflow; the consumer retries for 40 s, which outlasts the relay. A record that still fails goes to `custody.deposit-notifications.v1-dlq` or `custody.deposit-dropped-notifications.v1-dlq` for an operator. While one record retries, the rest of its partition waits.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
