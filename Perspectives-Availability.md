# Availability perspective

**Review question:** does crypto-swap keep each Exchange moving, or visibly stopped for an operator, through failures and releases, and does it recover within target?

**Scope:** the five services, Kafka and the outboxes, the Exchange Workflow on Temporal, MySQL, the vendors, and the release path. crypto-swap v1 is **not deployed** (README): no instance count, replication, backup or deploy process exists. Findings come from code and configuration defaults.

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14. Legend in [README.md](Perspectives#how-to-read-a-review).

## Sub-questions

| ID | Sub-question | Requirements | Verdict |
|---|---|---|---|
| AV-1 | Is there an availability target and a recovery objective (RTO, RPO) to design against? | R1 | unverified |
| AV-2 | When one message, record, process or vendor call fails, does only that Exchange stop, does nothing happen twice, and does an operator see it and recover it? | R2, R3, R4, R6, R9, R11 | missed |
| AV-3 | Can a release ship without stopping Exchanges already in flight? | R5, R7 | unverified |
| AV-4 | Can each platform dependency (MySQL, Kafka, Temporal Cloud, vendors) be reached, with the redundancy and backups a target needs? | R8, R10 | missed |

## Views used

| View | File | Why |
|---|---|---|
| Concurrency | [README.md](Concurrency), [exchange-lifecycle.md](Concurrency-Exchange-Lifecycle), [ledger-posting.md](Concurrency-Ledger-Posting) | Outbox give-up, dead letters, head-of-line blocking |
| Deployment | [README.md](Deployment), [l3-production-target.md](Deployment-L3-Production-Target) | What production would run on, and what is open |
| Development | [README.md](Development) | Release order and the missing deploy process |
| Operational | [uc-18](UC-18-Recover-A-Stopped-Exchange), [uc-04](UC-04-Receive-A-Deposit) | How an operator recovers; how a deposit arrives |

## Requirements

| ID | Requirement | Supplied by |
|---|---|---|
| R1 | Availability target, RTO and RPO | none stated |
| R2 | Each wait for a result has a timeout; then the Exchange stops for an operator, whose retry republishes the same reference | [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md) |
| R3 | Every consumed topic has bounded retries and a dead-letter topic; a dead letter raises an alert | [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md) |
| R4 | Alert on any FAILED outbox record and on NEW records older than 5 minutes; publish the `outbox.records` gauge (`NEW`, `FAILED`) and `messaging.dlq.messages` | Architecture Standards rev 178 (copy 2026-12-02), Observability and Outbox |
| R5 | Liveness and readiness probes on the management port | ADR-0018, Architecture Standards |
| R6 | An unavailable vendor answers 503 so the caller may retry | [ADR-0019](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0019-vendor-failures-answer-503-or-500.md) |
| R7 | A Workflow change replays recorded histories; binds from the first environment that keeps Exchanges in flight | [ADR-0030](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0030-exchange-workflow-changes-replay-recorded-histories.md) |
| R8 | Production uses Temporal Cloud | [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md) |
| R9 | Estimates and creation depend on venue-, custody- and compliance-service being up (accepted consequence) | [ADR-0008](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0008-monorepo-of-five-hexagonal-services.md) |
| R10 | Backups and point-in-time recovery for the Ledger and the Exchange record | none stated |
| R11 | Each Exchange gets each notice at most once; a redelivered Status event sends nothing; only a send whose outcome is unknown is tried again | spec `exchange-notices`, [ADR-0028](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0028-email-notices-go-through-postmarks-http-api.md) |

## Annotations

| View | Element or relationship | Characteristic | Source, date | Requirement | Verdict |
|---|---|---|---|---|---|
| [concurrency](Concurrency) | Outboxes of custody-, venue-, ledger-, compliance-service | `max-retries: 5` then FAILED; `stop-on-first-failure: true` holds every later record of that key for good; a short Kafka outage is enough | Each service's `application.yml`; 2026-12-14; code default | R2, R4 | missed |
| [concurrency](Concurrency) | Operator retry after a wait timeout | Republishes the same reference; the acting service answers a settled reference with nothing, and the result sits behind the FAILED record, so the retry does not unblock it | Concurrency risk 1, ADR-0024; 2026-12-14; code | R2 | missed |
| [concurrency](Concurrency) | exchange-service outbox | `max-retries: 2147483647`: a record that keeps failing holds the rest of its Exchange for ever | exchange `application.yml`; 2026-12-14; code default | R2 | unverified |
| [component-map](Context-Component-Map) | L4 Ledger Outbox, O6 Compliance Outbox | No `outbox.records` gauge; only the `outbox.records.failed` counter. exchange-, custody- and venue-service have `OutboxMetrics` | Code search; 2026-12-14; code | R4 | missed |
| [l3-production-target](Deployment-L3-Production-Target) | Probes and metrics scraper | No alert rule exists in the repository for DLQ, FAILED or stale NEW records; scraper and alerting are open | Code search, deployment open question 9; 2026-12-14; target | R3, R4 | unverified |
| [concurrency](Concurrency) | `ledger-posting-requests-dlq` | ledger-service has no `DlqPartitionFunction`; a dead letter goes to its source partition number and is lost if the DLQ has fewer partitions | `MessagingConfiguration.java` present in four services only; 2026-12-14; code | R3 | missed |
| [concurrency](Concurrency) | Result topics into exchange-service | One record per poll, retried up to 40 s of back-off, longer while Temporal is unreachable; every other Exchange on that partition waits | Concurrency risk 4; 2026-12-14; code default | R1 | unverified |
| [concurrency](Concurrency-Vendor-Polling-And-Reconciliation) | C2 BitGo Webhook Receiver | A missed webhook relies on BitGo redelivery; nothing polls BitGo for missed deposits; BitGo's retry policy | `??` | R1 | unverified |
| [notices](Concurrency-Notices) | E13 Notifier | Checks `exchange_notice`, sends through Postmark, then records. A crash or failed insert after a successful send makes the redelivery send again; two deliveries at once can both send | `ExchangeStatusChangedHandler.java`, concurrency risk 8; 2026-12-14; code | R11 | missed |
| [l2-containers](Context-L2-Containers) | Guest to E1 for Estimate and creation | Fails with 503 when venue-, custody- or compliance-service is down | ADR-0008, ADR-0019; 2026-12-14; code | R6, R9 | met |
| [l3-production-target](Deployment-L3-Production-Target) | Management port 8081 | Liveness and readiness groups enabled in every service | ADR-0018, base `application.yml`; 2026-12-14; code | R5 | met |
| [development](Development) | `ExchangeWorkflowReplayTest` in `make fast` | Replays recorded histories of running and finished Exchanges | ADR-0030; 2026-12-14; workstation, CI | R7 | met |
| [development](Development) | Deploy | No Dockerfile, no deploy workflow, no rolling or blue-green plan | Development view; 2026-12-14; none | R1, R7 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | exchange-service to Temporal Cloud | No TLS or API key configured, so the worker cannot connect | `TemporalConfiguration.java`; 2026-12-14; code | R8 | missed |
| [l3-production-target](Deployment-L3-Production-Target) | MySQL, Kafka | Managed or self-run, replication and backups all open | Deployment open questions 5, 6; 2026-12-14; target | R10 | unverified |
| [concurrency](Concurrency) | Instance count per service | Not stated anywhere; the design allows any number | Concurrency open question; 2026-12-14; target | R1 | unverified |

## Conclusions

**AV-1, target: unverified.** No availability target, RTO or RPO is written anywhere. Without one, no finding below can be sized.
- Follow-up (gap): ask the owner for an availability target for the Guest routes and the webhook, and RTO and RPO for the Ledger and the Exchange record.

**AV-2, failure isolation and recovery: missed.** ADR-0024 promises that a stopped Exchange waits for an operator, whose retry recovers it. That breaks when custody-, venue-, ledger- or compliance-service gives up an outbox record: every later result of that Exchange in that service waits behind it, and the operator's retry changes nothing. ledger-service can also lose a dead letter, and two services do not publish the gauge the standard's stale-record alert needs. No alert rule exists yet. Separately, the Notifier can send the same notice twice after a crash, which the spec's at-most-once rule does not allow; ADR-0028 accepts a repeat only when the send's outcome is unknown.
- Follow-up (ADR proposal): decide what happens to a FAILED outbox record: retry for ever as exchange-service does, or a tool and runbook to republish it and unblock its key.
- Follow-up (gap): add a `DlqPartitionFunction` to ledger-service, and `OutboxMetrics` to ledger- and compliance-service.
- Follow-up (gap): record a notice as being sent before the Postmark call, or accept the crash window in an ADR-0028 amendment.
- Follow-up (gap): write the alert rules for `messaging.dlq.messages`, FAILED outbox records and NEW records older than 5 minutes, once the scraper is chosen.

**AV-3, releases: unverified.** The Workflow side is ready: the replay test runs in every `make fast`. But nothing deploys, so rolling updates, the order of service releases and the drain of consumers have never been tried.
- Follow-up (gap): the deploy process ([development open question 2](Development#open-questions)) must say how instances are replaced and in what order services ship.

**AV-4, platform dependencies: missed.** ADR-0005 makes Temporal Cloud the production runtime, and exchange-service cannot authenticate to it today, so no Exchange could run (also in [security.md](Perspectives-Security)). Every other platform choice, and so every backup and replica, is open.
- Follow-up (gap): add Temporal Cloud credentials; choose MySQL and Kafka hosting with replication and backups that meet the AV-1 targets.
- Follow-up (gap): ask BitGo for its webhook retry policy, and decide whether a job polls for missed deposits.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
