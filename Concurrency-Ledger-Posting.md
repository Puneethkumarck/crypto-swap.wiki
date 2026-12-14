# P4 Ledger posting

**Concern:** a Posting request can be delivered more than once and must post once. Its result drives a Workflow wait, so a lost result stops an Exchange.

**Initiators:** P3 (Activities request the deposit, sweep, Venue Order, payout, refund, return and holding Postings), P1 (an operator approves a Write-off), Unassigned Deposits (deposits no Exchange holds and their returns). **Feeds:** P3 (Posting results as signals), Unassigned Deposits and Write-offs.

## Level 2

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  subgraph EXC["exchange-service [Container: Spring Boot]"]
    REQ["Posting requesters<br/>[Processing unit: Activities, HTTP requests, consumers]<br/>Workflow Activities, Write-offs, Unassigned Deposits"]:::component
    XREL["Exchange Outbox relay<br/>[Processing unit: Namastack poller, every 2 s]"]:::component
    PRC["postingResult consumer<br/>[Processing unit: Kafka consumer group exchange-service]"]:::component
    TOUT[("exchange_outbox_record<br/>[Store: table]")]:::store
    TWO[("exchange_write_off,<br/>exchange_unassigned_deposit<br/>[Store: tables]")]:::store
  end

  KPR[("ledger-posting-requests<br/>[Topic]")]:::store
  KPRD[("ledger-posting-requests-dlq<br/>[Topic]")]:::store
  KRS[("ledger-posting-results<br/>[Topic]")]:::store

  subgraph LEC["ledger-service [Container: Spring Boot]"]
    PC["Posting Consumer<br/>[Processing unit: Kafka consumer group ledger-service]"]:::component
    LREL["Ledger Outbox relay<br/>[Processing unit: Namastack poller, every 2 s]<br/>5 retries, then FAILED"]:::component
    LDL["Dead-letter consumer<br/>[Processing unit: Kafka consumer group ledger-service-dead-letters]"]:::component
    API["Internal Ledger API<br/>[Processing unit: HTTP request, read-only]"]:::component
    TPO[("posting, posting_entry, posting_refusal<br/>[Store: tables, unique reference]")]:::store
    TBAL[("account_balance_view<br/>[Store: view]")]:::store
    TLO[("ledger_service_outbox_record<br/>[Store: table]")]:::store
  end

  TMP["Temporal<br/>[Container: workflow engine]"]:::infra
  OPS(["Operator<br/>[Persona]"]):::person

  REQ -- "PostingRequestedEvent, same transaction" --> TOUT
  XREL -- "Poll NEW records" --> TOUT
  XREL -- "Key: Exchange ID or Deposit Address [Kafka]" --> KPR
  KPR -- "Batch per poll" --> PC
  PC -- "Posting or refusal" --> TPO
  PC -- "PostingProcessedEvent, same transaction" --> TLO
  PC -- "After 3 attempts [Kafka]" --> KPRD
  KPRD -- "Dead letter" --> LDL
  LREL -- "Poll NEW records" --> TLO
  LREL -- "Key: Exchange ID or Deposit Address [Kafka]" --> KRS
  TPO -- "Sums" --> TBAL
  KRS -- "One record per poll" --> PRC
  PRC -- "depositPosted and other Posting signals [gRPC]" --> TMP
  PRC -- "Write-off or unassigned result" --> TWO
  OPS -- "Ops read of Postings [HTTP via exchange-service]" --> API
  API -- "Read" --> TBAL
```

| Shape / style | Meaning |
|---|---|
| Teal rectangle, `[Processing unit: ...]` | Something triggered on its own |
| Green cylinder | Data collection: `[Store: table]`, `[Store: view]` or `[Topic]` |
| Amber | Platform runtime |
| Edge label | The data element, and the transport when it leaves the container |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Posting requesters (exchange-service) | An Activity, an operator's Write-off approval, or an Unassigned Deposit change | Yes, across instances; on one Exchange they meet on its row's version | The request commits with the change that asks for it | Outbox key: Exchange ID, or Deposit Address for money no Exchange holds (`PostingRequest.key()`, `WriteOffPostingRequested.key()`) | Change and outbox record in one transaction | A reference per Posting, built from the Exchange ID and step; a retry of a refused Posting uses the next number (ADR-0024) |
| Exchange Outbox relay | Poll every 2 s | One instance per outbox partition | Per key, in order | As above | After the synchronous Kafka send | Retries for ever (see P3) |
| Posting Consumer | `ledger-posting-requests`, group `ledger-service` | One thread per instance; one instance per partition | One Posting per reference; each Posting balanced | Kafka key: Exchange ID or Deposit Address | One transaction writes the Posting (or the refusal) and the result's outbox record (`PostingCommandHandler.handle`); the offset follows | `posting.reference` is unique across Postings and refusals ([ledger-service.md](Information-Ledger-Service), created by `V1__19_create_ledger.sql`). A repeat with the same fingerprint is logged and answered with nothing; another fingerprint under the same reference fails as `ReferenceReusedException` and dead-letters. 3 attempts, waits 1, 2 s (`application.yml`). Balances are a view over Postings, so no shared balance row is updated |
| Ledger Outbox relay | Poll every 2 s | One instance per outbox partition | A later result must not overtake an earlier one of the same key | Exchange ID or Deposit Address | After the synchronous Kafka send | 5 retries, then FAILED and counted (`LedgerOutboxHandler.onRetriesExhausted`). The FAILED record is never sent and every later result of its key waits behind it, so nothing overtakes it, as the `application.yml` comment says, but nothing more is sent either |
| Dead-letter consumer | `ledger-posting-requests-dlq`, group `ledger-service-dead-letters` | One thread per instance | None | No `DlqPartitionFunction`: the binder writes to the partition number the record came from | After the log line | Log and count only |
| postingResult consumer (exchange-service) | `ledger-posting-results`, group `exchange-service` | One thread per instance; one instance per partition | Per Exchange in order | Exchange ID or Deposit Address | A Write-off or unassigned result writes in its own transaction; an Exchange result is a signal (`PostingResultConsumer`) | 5 attempts, waits 1, 3, 9, 27 s, one record per poll. The Workflow applies a result only for the reference it awaits |
| Internal Ledger API | Ops Console read through exchange-service | Yes | Read committed data | n/a: read-only | n/a: no writes | n/a: no effect to repeat |

## Narrative

Postings are append-only. Each request carries a reference, and the reference is unique across Postings and refusals, so the first delivery decides and every later one is a no-op. The fingerprint check catches a reference reused for a different Posting, which is a bug and goes to the dead-letter topic.

Balances are not stored. `account_balance_view` sums the Postings, so two Postings on the same account never contend for one row, and the consumer needs no lock.

Requests and results are keyed by the Exchange ID, or by the Deposit Address for money no Exchange holds, so each Exchange's Postings are applied in the order the Workflow asked for them. The ledger-service relay gives up a result after 5 retries, and the key's later results stop behind it. The Workflow then waits until `posting-timeout` (30 minutes) and stops the Exchange for an operator. The holding move's Posting is the one wait past which the Workflow goes on (ADR-0024).

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
