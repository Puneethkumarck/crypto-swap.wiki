# Concurrency viewpoint

**Question:** where does work on one Exchange, one Deposit Address or one vendor send overlap, and what keeps the overlap from changing money or state twice?

**Audience:** technical leads and engineers who change a consumer, a job, the Exchange Workflow or a service's instance count. Operators who need to know where a stuck or dead-lettered item waits.

**Snapshot:** the `docs/architecture-model` branch, 2026-12-14. Element names follow [component-map.md](Context-Component-Map) and the topic table there. Domain words follow [CONTEXT.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/CONTEXT.md).

**Path convention:** a Java path is relative to `<service>/<service>/src/main/java/com/cryptoswap/<short name>/`, as in the component map. `application.yml` means `<service>/<service>/src/main/resources/application.yml`.

## Level 1: pipelines

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  G(["Guest<br/>[Persona]"]):::person
  O(["Operator<br/>[Persona]"]):::person
  BG["BitGo<br/>[External system]"]:::external
  BN["Binance<br/>[External system]"]:::external
  DI["Didit<br/>[External system]"]:::external
  PM["Postmark<br/>[External system]"]:::external
  CLK["Schedules<br/>[Container: platform, Spring scheduler and ShedLock]<br/>Fixed delays per job"]:::infra

  P1["P1 Guest and operator requests<br/>[Data pipeline]<br/>Concern: overlapping requests on one Exchange"]:::container
  P2["P2 Deposit intake<br/>[Data pipeline]<br/>Concern: repeated and racing webhook hints"]:::container
  P3["P3 Exchange lifecycle<br/>[Data pipeline]<br/>deposit, screen, sweep, convert, payout or refund<br/>Concern: at-least-once requests that move coins"]:::container
  P4["P4 Ledger posting<br/>[Data pipeline]<br/>Concern: one Posting per reference"]:::container
  P5["P5 Notices<br/>[Data pipeline]<br/>Concern: one email per notice kind"]:::container
  P6["P6 Vendor polling and reconciliation<br/>[Data pipeline]<br/>Concern: jobs on several instances"]:::container
  P7["P7 Deposit Address pool<br/>[Data pipeline]<br/>Concern: one address, one holder"]:::container

  G -- "Create, view, act [HTTP]" --> P1
  O -- "Ops actions [HTTP]" --> P1
  BG -- "Transfer webhook hint [HTTPS]" --> P2
  CLK -- "Fixed-delay trigger" --> P6
  CLK -- "Cleanup trigger" --> P1

  P1 -- "Reserve Deposit Address [HTTP]" --> P7
  P1 -- "Workflow start and action signals [outbox]" --> P3
  P1 -- "Write-off Postings [Kafka]" --> P4
  P2 -- "Deposit notifications and send results [Kafka]" --> P3
  P2 -.-|"Shares the pool row lock"| P7
  P1 -- "Status changes [Kafka]" --> P5
  P3 -- "Posting requests [Kafka]" --> P4
  P4 -- "Posting results [Kafka]" --> P3
  P3 -- "Status changes [Kafka]" --> P5
  P3 -- "Watch and withdraw requests [Kafka]" --> P6
  P6 -- "Credits and withdrawal results [Kafka]" --> P3
  P3 -- "Address release [Kafka]" --> P7

  P2 -- "Fetch transfer [HTTPS]" --> BG
  P3 -- "Sends [HTTPS]" --> BG
  P3 -- "Venue Orders, withdrawals [HTTPS]" --> BN
  P6 -- "Deposit and withdrawal history [HTTPS]" --> BN
  P6 -- "Webhook registration [HTTPS]" --> BG
  P3 -- "Deposit and address screening [HTTPS]" --> DI
  P1 -- "Recipient Address screening [HTTP, via compliance-service]" --> DI
  P5 -- "Email [HTTPS]" --> PM
```

| Shape / style | Meaning |
|---|---|
| Blue rectangle, `[Data pipeline]` | One end-to-end pipeline; its file opens it at level 2 |
| Stadium, grey | Persona that starts a pipeline |
| Dashed border | External system |
| Amber | Platform runtime that triggers work (the schedulers) |
| Solid arrow | Data flows from one pipeline to the next, labelled with the data and transport |
| Dotted line | Two pipelines share a lock, not data |

### The pipelines

| Pipeline | Initiator | Depends on | Main concern | File |
|---|---|---|---|---|
| P1 Guest and operator requests | Guest, Operator, cleanup schedule | P7 (address at creation) | Guest, operator and Workflow Activities write the same `exchange` row at once; parallel creations from one IP | [guest-and-operator-requests.md](Concurrency-Guest-And-Operator-Requests) |
| P2 Deposit intake | BitGo webhook | P7 (pool lock), P6 (webhooks kept registered) | BitGo sends one hint per confirmation count and may redeliver; drops race live reports | [deposit-intake.md](Concurrency-Deposit-Intake) |
| P3 Exchange lifecycle | P1 (Workflow start), P2 (deposit) | P4, P6, P7 | Kafka delivers each request at least once, and a request can move coins; one Workflow per Exchange ID orders the steps | [exchange-lifecycle.md](Concurrency-Exchange-Lifecycle) |
| P4 Ledger posting | P3, P1 (Write-offs), Unassigned Deposits | none | A redelivered request must post once; results drive Workflow waits | [ledger-posting.md](Concurrency-Ledger-Posting) |
| P5 Notices | Status changes from P3 and P1 | Postmark | An email is sent before it is recorded | [notices.md](Concurrency-Notices) |
| P6 Vendor polling and reconciliation | Schedules | P3 (opens watches and withdrawals) | Jobs on every instance; ShedLock keeps one run at a time, for at most 10 minutes | [vendor-polling-and-reconciliation.md](Concurrency-Vendor-Polling-And-Reconciliation) |
| P7 Deposit Address pool | P1 (reserve), P3 (release), P2 (deposit attribution) | BitGo (new addresses) | A slot is claimed across a vendor call; release must not free an address another Exchange holds | [deposit-address-pool.md](Concurrency-Deposit-Address-Pool) |

## Cross-cutting mechanisms

**Partitioning by Exchange ID.** Every outbox record is keyed by the Exchange ID, so Kafka keeps one Exchange's events in order on one partition (ADR-0014). Money no Exchange holds is keyed by the Deposit Address instead: custody-service's deposit and drop notifications with no Exchange, `RETURN_DEPOSIT` transfers, their Postings, and Write-offs with no Exchange (`DepositNotified.key()`, `PostingRequest.key()`, `WriteOffDue.key()`). Order holds per topic only. A Workflow that reads several result topics gets no order across them; it buffers each signal and applies it by reference.

**Outbox commit boundaries.** Every service writes its state change and its outbound event to `<prefix>_outbox_record` in one transaction (Namastack `Outbox.schedule`, `Propagation.MANDATORY` in exchange-service's `infrastructure/stream/OutboxEventPublisher.java`). A relay on each instance polls every 2 s, 20 records at a time. Namastack hashes each key to one of 256 partitions and spreads them across live instances through `<prefix>_outbox_instance` and `<prefix>_outbox_partition`, so one key is relayed by one instance at a time, in order. `stop-on-first-failure: true` stops a key at its first record that did not complete. Kafka sends are synchronous (`producer.sync: true`), so a broker that does not take the record fails the attempt.

**Give-up differs by service.** exchange-service retries a record for ever (`max-retries: 2147483647`), so a record that keeps failing holds every later record of its Exchange. custody-, venue-, ledger- and compliance-service stop after 5 retries: 31 s of back-off plus the time each synchronous send waits. The record is then FAILED, logged and counted on `outbox.records.failed`, and is never sent. A FAILED record keeps `completed_at` empty, and with `stop-on-first-failure` Namastack skips every key that has an earlier incomplete record (`noEarlierIncompleteRecord` in Namastack 2.0.0's `DefaultJdbcOutboxRecordQueries`). So every later record of that Exchange in that service waits too, until someone deals with the FAILED one. Nothing is overtaken, but nothing more of that key is sent.

**At-least-once delivery and idempotent references.** Kafka and the outbox both deliver at least once. Each request carries an idempotent reference built from the Exchange ID and the step (ADR-0024). Each acting service stores it under a unique key (`transfer.idempotency_reference`, `venue_order.idempotency_reference`, `posting.reference`, the screening references) and answers a repeat with no new effect. A repeat of a settled request publishes nothing again: the redelivery fixes a lost request, not a lost result.

**Claims across vendor calls (ADR-0022).** A send that changes the world is held by `claimed_until`, committed in a short transaction before the vendor call. Nothing holds a row lock across the call.

| Claim | Duration | Vendor calls it covers | Retries that outlast it |
|---|---|---|---|
| custody transfer | `TRANSFER_CLAIM` 30 s | look-up, address check, send: 3 x (2 s + 5 s) = 21 s | 5 attempts, waits 1, 3, 9, 27 s = 40 s |
| venue Venue Order | `VENUE_ORDER_CLAIM` 30 s | 4 x (2 s + 5 s) = 28 s | 5 attempts, waits 1, 3, 9, 27 s = 40 s |
| venue withdrawal | `WITHDRAWAL_CLAIM` 30 s, restarted just before the send and kept after an unknown outcome | history look-up, send: 2 x 7 s | 5 attempts, waits 2, 6, 18, 54 s; the last wait alone outlasts the claim |
| custody Deposit Address slot | `DEPOSIT_ADDRESS_CLAIM` 15 s | issue address: 2 s + 5 s | the caller waits at most twice the claim (30 s) for a same-Exchange claim |

**One Workflow per Exchange ID.** The Exchange Workflow's ID is the Exchange ID, and a start that finds it running counts as done (`TemporalWorkflowStarter`, `WORKFLOW_ID_REUSE_POLICY_REJECT_DUPLICATE`). Temporal runs one Workflow task at a time per execution, so the Workflow code is single-threaded for its Exchange whichever instance runs it. Signals queue in the order Temporal receives them. The Workflow keeps them in lists and applies only the one that answers the reference it waits on; it ignores a redelivered or stale one.

**ShedLock for jobs.** Every scheduled job that changes state carries `@SchedulerLock` with `lockAtMostFor = "PT10M"` on a `shedlock` table in its service's database (`JdbcTemplateLockProvider`, database time). Only one instance runs a job at a time. No job sets `lockAtLeastFor`, and each instance keeps its own fixed delay, so with N instances a job can run up to N times per period, one run after another. A run longer than 10 minutes loses the lock, and another instance may start the same job alongside it.

**Dead-letter topics.** Every consumer binding has bounded retries and a dead-letter topic: `<topic>-dlq` in custody-, venue-, ledger- and exchange-service, `<topic>-dlt` in compliance-service. A consumer group `<service>-dead-letters` logs each dead letter and counts it on `messaging.dlq.messages`, which the alert watches. A `DlqPartitionFunction` bean places dead letters by key in exchange-, custody-, venue- and compliance-service. ledger-service has none, so the binder writes a dead letter to the partition number it was read from.

## Multiple instances of each service

No consumer binding sets `concurrency`, so each instance runs one consumer thread per binding. Parallel work per topic is the smaller of the instance count and the partition count. No topic declares a partition count in the services' configuration.

| Service | What is shared across instances | What is per instance | What a second instance changes |
|---|---|---|---|
| exchange-service | `exchange` rows (optimistic `@Version`), outbox partitions, `shedlock`, Temporal task queue `exchange-workflow` | Temporal worker (SDK default options), sticky Workflow cache, consumer threads | Workflow tasks and Activities spread across instances. Two Activities of one Exchange, or an Activity and an HTTP request, can meet on the same row; the loser gets a retryable `ConcurrentChangeException` or 409 `CSW-EXC-0022` |
| custody-service | `deposit_address_pool` row lock per Asset, `claimed_until` on slots and transfers, outbox partitions, `shedlock` | Webhook request threads, consumer threads, `transfer.webhooks.reconciliation.failed` gauge | Webhooks for one Asset queue on the pool row. Gauges read whichever instance last ran the job |
| venue-service | `claimed_until` on Venue Orders and withdrawals, `@Version` on watches, outbox partitions, `shedlock` | Poll cursors (`AtomicReference` in `DepositCreditService` and `WithdrawalConfirmationService`), each instance's 30 s schedule | Polls run up to once per instance per 30 s, so Binance sees more calls. Each instance pages from its own cursor when it wins the lock, so paging is fair per instance only |
| ledger-service | Unique `posting.reference`, outbox partitions | Consumer threads | Postings of one key stay on one partition; balances are a view, so there is no hot balance row |
| compliance-service | Unique screening references, outbox partitions | Consumer threads | A redelivery after a rebalance can call Didit again for a reference still being screened; the second record loses on the unique key and changes nothing |

## Top concurrency risks

1. **A failed outbox record in custody-, venue-, ledger- or compliance-service stops that Exchange's results there.** These services give up a record after 5 retries: 31 s of back-off plus the send waits, so a short Kafka outage is enough. The record is never sent, and every later record with the same key waits behind it for good. The Workflow sees only its wait's timeout (30 minutes to 2 hours). The operator's retry republishes the same reference, and the acting service answers a settled reference with nothing, so the retry does not help. Someone must find the FAILED record and deal with it in the database.
2. **The Venue Order claim has almost no margin.** It is 30 s against four Binance calls of up to 7 s each (28 s). Learnings say the Binance client runs on a bare `Http2Client` whose body read is not bounded. A slow delivery can outlive its claim, and a second delivery then looks the order up while the first still waits. A Venue Order is never placed again after an attempt, so the cost is a dead letter, not a double fill. A withdrawal does resend when the history shows nothing, which leaves ADR-0022's history-lag gap.
3. **A long poll loses its ShedLock.** `DepositCreditPollJob` and `WithdrawalConfirmationPollJob` ask about up to 100 items each run, at up to 7 s each: 700 s, past `lockAtMostFor` of 600 s. A second instance may then poll the same items. The `isWatching` and `isAwaitingConfirmation` filters and `@Version` stop a second credit or completion, so the cost is doubled Binance calls and rate limits.
4. **Head-of-line blocking on result topics.** exchange-service reads one record per poll and retries it for up to 40 s of back-off, longer while Temporal is unreachable (up to 15 min allowed). Every other Exchange on that partition waits meanwhile.
5. **Parallel creations from one IP can pass the open-Exchange limit (accepted by the spec).** `CreationLimiter.admit` records the attempt, then counts open Exchanges with no lock on that count, and the Exchange is inserted seconds later. Each parallel request can see the same count, so the open-Exchange limit holds per request, not across them. Each one also takes a Deposit Address. The `creation-limits` spec accepts this: a creation still in flight is not yet an Exchange and does not count, and the rate limit (10 attempts per IP per hour by default, which the spec requires to hold under concurrent requests) bounds how many there can be. The performance perspective judges it met on that basis ([performance-and-scalability.md](Perspectives-Performance-And-Scalability), R8). Its residual cost is up to that many Deposit Addresses held per IP per hour.
6. **A Deposit Address can be held by an Exchange that never committed.** The slot is assigned in custody-service before exchange-service writes the Exchange. If that write fails, if the 15 s creation budget cancels the task with an interrupt (Spring's `CallableInterceptorChain.cancelTask`), or if exchange-service's 5 s read timeout ends a slow first assignment (custody may spend 7 s on BitGo), the slot stays assigned. Only a retry with the same idempotency key, which reuses the bound Exchange ID, picks it up again.
7. **ledger-service dead letters are placed by partition number.** It has no `DlqPartitionFunction`. If `ledger-posting-requests-dlq` has fewer partitions than its source, the binder cannot write some dead letters (learnings, #20 and #73).
8. **The Notifier can send an email twice.** It checks `exchange_notice`, sends through Postmark and then records the notice. A crash or a failed insert between the send and the record makes the redelivery send again.

## Trace

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Guest to Ingress: pages, `/v1/guest` requests | L2 containers | P1 | concurrency | traced |
| Ingress to website: pages | L2 containers | P1 (Status Page poll loop) | concurrency | traced |
| Ingress to exchange-service: `/v1/guest/**` | L2 containers | P1 | concurrency | traced |
| BitGo to Ingress: webhook hint | L2 containers | P2 | concurrency | traced |
| Ingress to custody-service: webhook | L2 containers | P2 | concurrency | traced |
| Operator to exchange-service: `/ops/v1/**` | L2 containers | P1 | concurrency | traced |
| exchange-service to custody-service: Deposit Address, address checks, network fees | L2 containers | P7 (reserve), P1 (address checks), P3 (fee estimate in refund and holding Activities) | concurrency | traced |
| exchange-service to venue-service: Estimates, funding address | L2 containers | P1 (Estimates), P3 (funding address and fresh terms before the sweep) | concurrency | traced |
| exchange-service to compliance-service: Recipient Address screening, compliance record | L2 containers | P1 | concurrency | traced |
| exchange-service to ledger-service: Postings for Ops | L2 containers | P1 (read-only) | concurrency | traced |
| exchange-service to Kafka: requests | L2 containers | P3, P4, P7 | concurrency | traced |
| Kafka to exchange-service: results | L2 containers | P2, P3, P4 | concurrency | traced |
| custody-service and Kafka | L2 containers | P2, P3, P7 | concurrency | traced |
| venue-service and Kafka | L2 containers | P3, P6 | concurrency | traced |
| ledger-service and Kafka | L2 containers | P4 | concurrency | traced |
| compliance-service and Kafka | L2 containers | P3 | concurrency | traced |
| exchange-service to Temporal: start, signal, Activity tasks | L2 containers | P3 | concurrency | traced |
| exchange-service to Postmark | L2 containers | P5 | concurrency | traced |
| custody-service to BitGo | L2 containers | P2, P3, P6, P7 | concurrency | traced |
| venue-service to Binance | L2 containers | P1 (prices), P3, P6 | concurrency | traced |
| compliance-service to Didit | L2 containers | P1, P3 | concurrency | traced |
| exchange-service to `exchange_service` database | L2 containers | P1, P3, P4, P5 tables below | concurrency | traced |
| custody-service to `custody_service` database | L2 containers | P2, P3, P6, P7 tables below | concurrency | traced |
| venue-service to `venue_service` database | L2 containers | P3, P6 tables below | concurrency | traced |
| ledger-service to `ledger_service` database | L2 containers | P4 tables below | concurrency | traced |
| compliance-service to `compliance_service` database | L2 containers | P3 tables below | concurrency | traced |
| Topic `custody.deposit-notifications.v1` and `-dlq` | P2 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `custody.deposit-dropped-notifications.v1` and `-dlq` | P2 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `custody.transfer-requests.v1` and `-dlq` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `custody.transfer-results.v1` and `-dlq` | P2, P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `custody.deposit-address-releases.v1` and `-dlq` | P7 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `venue-watch-deposit-commands` and `-dlq` | P3, P6 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `venue-deposit-watch-status-notifications` and `-dlq` | P6 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `venue-place-order-commands` and `-dlq` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `venue-venue-order-status-notifications` and `-dlq` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `venue-withdraw-commands` and `-dlq` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `venue-withdrawal-status-notifications` and `-dlq` | P6 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `ledger-posting-requests` and `-dlq` | P4 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `ledger-posting-results` and `-dlq` | P4 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `compliance-deposit-screening-requests` and `-dlt` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `compliance-deposit-screening-results` and `-dlq` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `compliance-address-screening-requests` and `-dlt` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `compliance-address-screening-results` and `-dlq` | P3 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Topic `exchange-exchange-status-notifications` and `-dlq` | P5 | Kafka topic table; payload in [events.md](Information-Events) | component map, information | traced |
| Table `exchange`, `exchange_creation_request` | P1, P3 | [exchange-service.md](Information-Exchange-Service) (created by `V1__12_create_exchange_and_outbox.sql`) | information | traced |
| Table `exchange_creation_attempt`, exchange `shedlock` | P1 | [exchange-service.md](Information-Exchange-Service) (created by `V10__46_creation_limits.sql`) | information | traced |
| Table `exchange_extra_deposit` | P2, P3 | [exchange-service.md](Information-Exchange-Service) (created by `V23__39_add_exchange_extra_deposits.sql`) | information | traced |
| Table `exchange_unassigned_deposit` | P2, P4 | [exchange-service.md](Information-Exchange-Service) (created by `V5__44_unassigned_deposit.sql`) | information | traced |
| Table `exchange_notice`, `exchange_action_token` | P5 | [exchange-service.md](Information-Exchange-Service) (created by `V13__41_notice_and_action_token.sql`) | information | traced |
| Table `exchange_operator_action` | P1 | [exchange-service.md](Information-Exchange-Service) (created by `V3__35_creation_pause_and_operator_action.sql`) | information | traced |
| Table `exchange_write_off` | P1, P4 | [exchange-service.md](Information-Exchange-Service) (created by `V27__186_add_exchange_write_off.sql`) | information | traced |
| Tables `exchange_outbox_record`, `_instance`, `_partition` | all | [exchange-service.md](Information-Exchange-Service) (created by `V1__12_create_exchange_and_outbox.sql`) | information | traced |
| Tables `deposit_address`, `deposit_address_pool` | P7, P2 | [custody-service.md](Information-Custody-Service) (created by `V1__10_create_deposit_address.sql`) | information | traced |
| Table `deposit`, `custody_outbox_*` | P2 | [custody-service.md](Information-Custody-Service) (created by `V2__17_create_deposit_and_outbox.sql`) | information | traced |
| Table custody `shedlock` | P6 | [custody-service.md](Information-Custody-Service) (created by `V3__77_create_shedlock.sql`) | information | traced |
| Table `transfer` | P3, P6 | [custody-service.md](Information-Custody-Service) (created by `V4__22_create_transfer.sql`) | information | traced |
| Tables `deposit_watch`, `venue_outbox_*`, venue `shedlock` | P3, P6 | [venue-service.md](Information-Venue-Service) (created by `V1__23_create_deposit_watch_and_outbox.sql`) | information | traced |
| Table `venue_order` | P3 | [venue-service.md](Information-Venue-Service) (created by `V2__25_create_venue_order.sql`) | information | traced |
| Table `venue_withdrawal` | P3, P6 | [venue-service.md](Information-Venue-Service) (created by `V3__27_create_venue_withdrawal.sql`) | information | traced |
| Tables `posting`, `posting_entry`, `posting_refusal` | P4 | [ledger-service.md](Information-Ledger-Service) (created by `V1__19_create_ledger.sql`) | information | traced |
| View `account_balance_view` | P4 | [ledger-service.md](Information-Ledger-Service) (created by `V1__19_create_ledger.sql`) | information | traced |
| Tables `ledger_service_outbox_*` | P4 | [ledger-service.md](Information-Ledger-Service) (created by `V2__19_create_outbox_tables.sql`) | information | traced |
| Table `address_screening` | P1, P3 | [compliance-service.md](Information-Compliance-Service) (created by `V1__11_create_address_screening.sql`) | information | traced |
| Tables `deposit_screening`, `compliance_service_outbox_*` | P3 | [compliance-service.md](Information-Compliance-Service) (created by `V2__20_create_deposit_screening_and_outbox.sql`) | information | traced |
| Table `review_decision` | P1 | [compliance-service.md](Information-Compliance-Service) (created by `V3__37_create_review_decision_and_kyc_document.sql`) | information | traced |
| Each component boundary drawn at level 2 | concurrency | Same name and container | component map | traced |

## Open questions

- **Partition counts.** No topic declares a partition count in the services' configuration, and the learnings forbid a `NewTopic` with one. How many partitions does each topic, and each dead-letter topic, get in each environment? That number caps parallel consumers and decides whether ledger-service's dead letters can be lost.
- **Instance counts.** No deployment in this repo states how many instances each service runs. This view assumes any number.
- **Recovering a FAILED outbox record.** Is there a runbook or tool to republish a record custody-, venue-, ledger- or compliance-service gave up on, and so unblock its key? The Workflow's operator retry cannot do it. ledger-service's `application.yml` says a later result never overtakes a failed earlier one; that is true, but because the key stops, not because the record is retried.
- **BitGo webhook redelivery.** A webhook that custody-service answers with an error relies on BitGo sending it again. Nothing in the repo states how often or for how long BitGo retries, and no job polls BitGo for missed deposits.
- **Temporal worker sizing.** The worker uses SDK defaults. Is that sized for Workflow and Activity load, and for Temporal Cloud's limits?
- **Orphaned Deposit Address slots.** Is anything expected to free a slot assigned to an Exchange ID that never committed?
- **Binance client bounds.** Will venue-service get custody-service's `DeadlineClient` treatment, so the Venue Order claim's time budget holds?
- **Binance history lag.** ADR-0022 asks the test environment to show how soon a withdrawal appears in the history. Until then the withdrawal claim's 30 s is a guess.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
