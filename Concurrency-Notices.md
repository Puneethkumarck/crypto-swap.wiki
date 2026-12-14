# P5 Notices

**Concern:** one email per notice kind per Exchange, while the Status topic is delivered at least once and Postmark is called before the notice is recorded.

**Initiators:** every Status change of an Exchange, written by P3's Activities and by P1's Guest and operator requests. **Depends on:** Postmark (ADR-0028).

## Level 2

![P5 Notices as numbered steps in five lanes: exchange-service, tables, Kafka, Postmark, Guest](img/conc_notices.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| Lane colour | Blue: exchange-service. Green: custody- and venue-service, and tables. Amber: ledger- and compliance-service. Purple: Kafka, Temporal and other pipelines. Grey: vendors. Yellow: people |
| `DEAD LETTER` card | Where a record goes once its retries are spent; it is off the main path |
| Containers | exchange-service is a Spring Boot container |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | Status writers (Activities and HTTP requests, Exchange Aggregate) → `exchange`, `exchange_outbox_record` | Stage and Status; `ExchangeStatusChangedEvent` in the same transaction | MySQL |
| 2 | Exchange Outbox relay (Namastack poller, every 2 s) → `exchange_outbox_record` | Poll NEW records | MySQL |
| 3 | Exchange Outbox relay → `exchange-exchange-status-notifications` | Status change, key: Exchange ID | Kafka |
| 4 | `exchange-exchange-status-notifications` → Notifier (consumer group `exchange-service-notifier`, Postmark Adapter) | One record per poll | Kafka |
| 5 | Notifier → `exchange`, `exchange_notice`, `exchange_action_token` | Read the Exchange, check the notice; new action token | MySQL |
| 6 | Notifier → Postmark | Email | HTTPS |
| 7 | Notifier → `exchange_notice` (one per Exchange and kind) | Record the notice after the send | MySQL |
| 8 | Postmark → Guest | Email with action link | Email |
| 9 | Notifier → `exchange-exchange-status-notifications-dlq` | After 5 attempts | Kafka |
| 10 | `exchange-exchange-status-notifications-dlq` → Dead-letter consumer (group `exchange-service-dead-letters`) | Dead letter | Kafka |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Status writers | An Activity or an HTTP request that changes the Stage's Status | Yes, guarded by the row's version (P1, P3) | A Status change is published only if the change commits | Exchange ID | Stage change and `ExchangeStatusChangedEvent` in one transaction | See P1 and P3 |
| Exchange Outbox relay | Poll every 2 s | One instance per outbox partition | One Exchange's Status changes in order | Exchange ID | After the synchronous Kafka send | Retries for ever |
| Notifier | `exchange-exchange-status-notifications`, its own group `exchange-service-notifier` so its offsets are its own (`application.yml`) | One thread per instance; one instance per partition | One notice per Exchange and kind | Kafka key: Exchange ID | No single transaction: the handler reads the Exchange, saves an action token, calls Postmark, then records the notice (`ExchangeStatusChangedHandler.handle`). The offset commits after that | Checks `exchange_notice` first and skips a recorded kind; the insert is guarded too (`notices.record` returns false for another delivery's row). A crash or a failed insert after the Postmark call makes the redelivery send again. 5 attempts, waits 1, 3, 9, 27 s; each attempt calls Postmark at most once, 2 s connect and 5 s read, no redirects |
| Dead-letter consumer | `exchange-exchange-status-notifications-dlq` | One thread per instance | None | By key (`DlqPartitionFunction`) | After the log line | Log and count only; personal data is kept out of the dead-letter headers (learnings #41) |

## Narrative

The Status topic is exchange-service's own. The Notifier reads it on a consumer group of its own, so a later consumer of the topic, such as Delegate webhooks (ADR-0006), keeps separate offsets. Records are keyed by the Exchange ID, so one Exchange's Status changes reach the Notifier in order.

The Notifier decides from the Exchange as it is now, not from the event alone. It sends only for Awaiting Approval, Refund Pending with no Refund Address, and Finished, and only once per kind. The guard is the notice row, written after Postmark accepts the email. Postmark is called outside any transaction, as the standards require of a vendor call. The price is a narrow window: if the instance dies after the send and before the insert, the record is delivered again and the Guest gets the email twice. A token issued for the first email stays valid, so the second email works too.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
