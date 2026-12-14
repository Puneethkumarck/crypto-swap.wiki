# P4 Ledger posting

**Concern:** a Posting request can be delivered more than once and must post once. Its result drives a Workflow wait, so a lost result stops an Exchange.

**Initiators:** P3 (Activities request the deposit, sweep, Venue Order, payout, refund, return and holding Postings), P1 (an operator approves a Write-off), Unassigned Deposits (deposits no Exchange holds and their returns). **Feeds:** P3 (Posting results as signals), Unassigned Deposits and Write-offs.

## Level 2

![P4 Ledger posting as numbered steps in six lanes: Operator, exchange-service, tables, Kafka, ledger-service, Temporal](img/conc_ledger_posting.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| Lane colour | Blue: exchange-service. Green: custody- and venue-service, and tables. Amber: ledger- and compliance-service. Purple: Kafka, Temporal and other pipelines. Grey: vendors. Yellow: people |
| `DEAD LETTER` card | Where a record goes once its retries are spent; it is off the main path |
| Unnumbered `READ ONLY` or `VIEW` card | The Ops read path, at any time; it changes nothing |
| Containers | exchange-service and ledger-service are Spring Boot containers; Temporal is the workflow engine |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | Posting requesters (Workflow Activities, Write-off HTTP requests, Unassigned Deposits consumers) | Ask for a Posting | in exchange-service |
| 2 | Posting requesters → `exchange_outbox_record` | `PostingRequestedEvent`, same transaction | MySQL |
| 3 | Exchange Outbox relay (Namastack poller, every 2 s) → `exchange_outbox_record` | Poll NEW records | MySQL |
| 4 | Exchange Outbox relay → `ledger-posting-requests` | Key: Exchange ID or Deposit Address | Kafka |
| 5 | `ledger-posting-requests` → Posting Consumer (consumer group `ledger-service`) | Batch per poll | Kafka |
| 6 | Posting Consumer → `posting`, `posting_entry`, `posting_refusal` (unique reference); `ledger_service_outbox_record` | Posting or refusal; `PostingProcessedEvent`, same transaction | MySQL |
| 7 | Ledger Outbox relay (Namastack poller, every 2 s; 5 retries, then FAILED) → `ledger_service_outbox_record` | Poll NEW records | MySQL |
| 8 | Ledger Outbox relay → `ledger-posting-results` | Key: Exchange ID or Deposit Address | Kafka |
| 9 | `ledger-posting-results` → postingResult consumer (consumer group `exchange-service`) | One record per poll | Kafka |
| 10 | postingResult consumer → Temporal | `depositPosted` and other Posting signals | gRPC |
| 11 | postingResult consumer → `exchange_write_off`, `exchange_unassigned_deposit` | Write-off or unassigned result | MySQL |
| 12 | Posting Consumer → `ledger-posting-requests-dlq` | After 3 attempts | Kafka |
| 13 | `ledger-posting-requests-dlq` → Dead-letter consumer (consumer group `ledger-service-dead-letters`) | Dead letter | Kafka |
| – | `posting` → `account_balance_view` (view) | Sums | MySQL |
| – | Operator → Internal Ledger API (HTTP request, read-only) | Ops read of Postings | HTTP via exchange-service |
| – | Internal Ledger API → `account_balance_view` | Read | MySQL |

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
