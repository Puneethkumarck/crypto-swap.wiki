# P2 Deposit intake

**Concern:** BitGo sends a webhook for each confirmation count it was asked for, to any custody-service instance, and may send one again. A live report and a drop of the same transfer can arrive together. The webhook body is only a hint.

**Initiator:** BitGo's transfer webhook. **Depends on:** P6 (the reconciliation job keeps the webhooks registered), P7 (the pool row lock). **Feeds:** P3 (deposit and drop notifications; send confirmations as transfer results), P4 (Postings of deposits no Exchange holds, through Unassigned Deposits).

## Level 2

![P2 Deposit intake as numbered steps in seven lanes: BitGo, Ingress, custody-service, tables, Kafka, exchange-service, Temporal and P3](img/conc_deposit_intake.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| Lane colour | Blue: exchange-service. Green: custody- and venue-service, and tables. Amber: ledger- and compliance-service. Purple: Kafka, Temporal and other pipelines. Teal: Ingress. Grey: vendors. Yellow: people |
| `DEAD LETTER` card | Where a record goes once its retries are spent; it is off the main path |
| Column header | A phase: one webhook request, the outbox relay, then exchange-service's consumers |
| Containers | custody-service and exchange-service are Spring Boot containers; Ingress is a platform container; Temporal is the workflow engine and runs the Exchange Workflow, ID = Exchange ID |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | BitGo → Ingress (platform) | Transfer hint, signed | HTTPS |
| 2 | Ingress → Webhook delivery | `/webhooks/bitgo/transfers` | HTTP |
| 3 | Webhook delivery (HTTP request; BitGo Webhook Receiver, Deposit Tracker) | Checks the signature | in custody-service |
| 4 | Webhook delivery → BitGo | Fetch transfer | HTTPS |
| 5 | Webhook delivery → `deposit_address_pool` (row lock per Asset), `deposit_address` | Lock pools, sorted by Asset; holder of the address | MySQL |
| 6 | Webhook delivery → `deposit` (unique transfer and address), `transfer`, `custody_outbox_record` | New deposit, more confirmations, drop; send confirmed; events in the same transaction | MySQL |
| 7 | Custody Outbox relay (Namastack poller, every 2 s) → `custody_outbox_record` | Poll NEW records | MySQL |
| 8 | Custody Outbox relay → `custody.deposit-notifications.v1`, `custody.deposit-dropped-notifications.v1`, `custody.transfer-results.v1` | `DepositNotification`, `DepositDroppedNotification`, `TransferSettledEvent` | Kafka |
| 9 | Both deposit topics → Deposit consumers (consumer group `exchange-service`; `depositNotification`, `depositDropped`) | One record per poll | Kafka |
| 10 | Deposit consumers → `exchange_extra_deposit`, `exchange_unassigned_deposit` | Later deposit record; deposit no Exchange holds | MySQL |
| 11 | Deposit consumers → Temporal (Exchange Workflow, ID = Exchange ID) | `depositSeen`, `depositDropped` | Temporal signal |
| 12 | `custody.transfer-results.v1` → P3 Exchange lifecycle | Transfer results | Kafka |
| 13 | Deposit consumers → `-dlq` | After 5 attempts | Kafka |
| 14 | `-dlq` → Dead-letter consumer (consumer group `exchange-service-dead-letters`) | Dead letter | Kafka |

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
