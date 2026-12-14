# Level 3: exchange-service components

**Reader:** developers changing exchange-service. **Question:** which component of exchange-service does what, and what does it exchange with the other containers?

exchange-service is the only service that knows what an Exchange is. It has 19 components, too many for one readable diagram, so this file has two:

1. **Guest and Ops side:** the HTTP APIs, creation, and the synchronous calls to the other services.
2. **Workflow side:** the Exchange and Extra Deposit Workflows on Temporal, the outbox, the result consumers, and the notices.

The Exchange Aggregate (E5), the Exchange Outbox (E12) and the Service Clients (E18) appear in both. Exchange Jobs (E19), the scheduled clean-up of creation attempts, is drawn only in diagram 1; it is described under [Exchange Jobs](#exchange-jobs-e19) and in the elements table. Paths below are relative to `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/`. All components store their data in the service's own MySQL database, `exchange_service`, which diagram 1 shows under the Repositories and diagram 2 leaves out.

## Diagram 1: Guest and Ops side

![exchange-service, Guest and Ops side, in six hexagonal layers: callers (Kafka result topics, Guest, Operator); inbound adapters (Result Consumers, Guest API, Ops Console API, Exchange Jobs, Notifier); orchestration (Exchange and Extra Deposit Workflows, Workflow Activities); domain (Exchange Aggregate; Estimator, Creation Guard, Action Tokens; Unassigned Deposits, Write-offs, Operator Audit Trail); outbound adapters (Exchange Outbox, Service Clients, Repositories, Postmark Adapter); dependencies (Kafka request topics, Temporal, the other services, MySQL, Postmark)](img/ctx_l3_exchange_service_1.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Layers 2 to 5 | The hexagonal layers of exchange-service: inbound adapters (`application`), orchestration, domain (`domain`), outbound adapters (`infrastructure`). ArchUnit enforces the direction |
| Box in layers 2 to 5 | A component of exchange-service; the type line starts with its ID (E1–E19) from [component-map.md](Context-Component-Map). A box named by IDs holds several components that share a layer and a role, one chip each |
| Numbers in a strip | The flows of the table below that cross it. A flow into the Domain layer reaches any component in it |
| Kafka at the top and at the bottom | Its result topics drive the service from the top; its request topics are written at the bottom |

| # | From → to | What it carries |
|---|---|---|
| 1 | Guest → Guest API (E1) | `/v1/guest/**` through the Ingress |
| 2 | Operator → Ops Console API (E2) | `/ops/v1/**`, admitted by the Operator Key Filter (E3, ADR-0025) |
| 3 | Kafka result topics → Result Consumers (E11) | Deposit, transfer, credit, Venue Order, withdrawal, Posting and screening results |
| 4 | Result Consumers → Workflows (E8, E9) | Signals by Exchange ID. Some results are applied with no Workflow, through flow 9's domain |
| 5 | Workflows → Workflow Activities (E10) | One Activity per step |
| 6 | Activities → Exchange Aggregate (E5) | Commands through `ExchangeCommandHandler`: change the Stage and write the request event in one transaction (ADR-0024) |
| 7 | Guest API → domain | Estimate (E4), creation checks (E6), action secret (E7), new Exchange (E5) |
| 8 | Ops Console API → domain | Reviews, recovery, Refund Address, Unassigned deposits, Write-offs, pause, audit (E15–E17) |
| 9 | Domain → Exchange Outbox (E12) | Events, Workflow starts, Guest and Operator signals, due Write-offs, in the same commit |
| 10 | Domain → Service Clients (E18) | Synchronous reads: Deposit Address, address checks, terms, funding address, screening, Postings |
| 11 | Domain → Repositories | Exchange, tokens, notices, limits, audit records |
| 12 | Notifier (E13) → Postmark Adapter (E14) | Composed notice (ADR-0028) |
| 13 | Outbox → Kafka request topics | Request events, keyed by Exchange ID |
| 14 | Outbox → Temporal | Workflow start and signals, retried until accepted |
| 15 | Service Clients → other services | `/internal/v1/**` (ADR-0017) |
| 16 | Postmark Adapter → Postmark | Email over HTTPS |
| 17 | Repositories → MySQL | `exchange_service` database |
| 18 | Exchange Jobs (E19) → domain | Deletes old creation attempts |

### Narrative: one creation

Follow **a new Exchange**. The Guest's browser posts a creation through the ingress to the Guest API (E1). The Creation Guard (E6) checks the attempts and open Exchanges for the Guest's keyed IP hash and whether the pair is paused ([ADR-0027](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0027-creation-limits-key-on-a-keyed-hash-of-an-ingress-set-ip.md)). The Estimator (E4) makes a fresh Estimate from venue-service's terms. Through the Service Clients (E18), custody-service validates the addresses, compliance-service screens them, and custody-service reserves a Deposit Address. The Exchange Aggregate (E5) records the Exchange with the action secret's hash and, in the same transaction, writes a Workflow start to the Exchange Outbox (E12). After commit, the outbox starts the Exchange Workflow on Temporal, keyed by the Exchange ID ([ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md)). Later Guest actions (a Refund Address, an approval answer) pass the Action Tokens check (E7) and reach the Workflow the same way, as signals through the outbox.

An Operator's request is admitted by the Operator Key Filter (E3) and handled by the Ops Console API (E2). Each order changes its domain (E5, E6, E15, E16) and writes an Operator Audit Trail (E17) record in the same transaction ([ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md)). A review decision is first recorded in compliance-service. Reads of Postings and the compliance record go straight to ledger-service and compliance-service. A reissued action link is emailed through the Postmark Adapter (E14); that flow, E7 to E14, is not in diagram 1's flow table.

## Diagram 2: Workflow side

![exchange-service, Workflow side, in six hexagonal layers: callers (Kafka Status topic, Kafka result topics, Temporal); inbound adapters (Notifier, Result Consumers); orchestration (Workflow Activities, Exchange and Extra Deposit Workflows); domain (Unassigned Deposits, Write-offs, Exchange Aggregate); outbound adapters (Postmark Adapter, Service Clients, Exchange Outbox); dependencies (Postmark, custody-service and venue-service, Temporal, Kafka request topics)](img/ctx_l3_exchange_service_2.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Box in layers 2 to 5 | A component of exchange-service; the type line starts with its ID from [component-map.md](Context-Component-Map). Workflows holds E8 and E9, one chip each |
| Numbers in a strip | The flows of the table below that cross it |
| Kafka and Temporal at the top and at the bottom | At the top they drive the service (result topics, the Status topic, Workflow tasks); at the bottom the service writes to them (request topics, the Status topic, starts and signals). Topic names are in the second table below |
| `Temporal gRPC` | Workflow task, Activity call or signal through the Temporal server |
| `Kafka` | Asynchronous event; exchange-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)) |
| `HTTP /internal` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | E12 Exchange Outbox → Temporal | Start, signal | Temporal gRPC |
| 2 | Temporal → E8 Exchange Workflow | Workflow tasks. E8: one per Exchange; timers, sweep, conversion, payout, refund, cooldown | Temporal gRPC |
| 3 | Temporal → E9 Extra Deposit Workflow | Workflow tasks. E9: one per Extra deposit; post, screen, return or refund | Temporal gRPC |
| 4 | E8 → E10 Workflow Activities | Activity calls | Temporal |
| 5 | E9 → E10 | Activity calls | Temporal |
| 6 | E10 → E5 Exchange Aggregate | Stage change | in process |
| 7 | E5 → E12 | Request event, Status change, in the Stage's transaction | in process |
| 8 | E18 Service Clients → E10 | Network-fee estimate, funding address | in process |
| 9 | custody-service → E18 | Network-fee estimate | HTTP `/internal` |
| 10 | venue-service → E18 | Funding address | HTTP `/internal` |
| 11 | E12 → custody topics | Transfer requests, address releases | Kafka |
| 12 | E12 → venue topics | Watch, Venue Order, withdraw commands | Kafka |
| 13 | E12 → ledger topics | Posting requests | Kafka |
| 14 | E12 → compliance topics | Deposit and Refund Address screening requests | Kafka |
| 15 | custody topics → E11 Result Consumers | Deposits, drops, transfer results | Kafka |
| 16 | venue topics → E11 | Credits, fills, withdrawals | Kafka |
| 17 | ledger topics → E11 | Posting results | Kafka |
| 18 | compliance topics → E11 | Screening decisions | Kafka |
| 19 | E11 → Temporal | Result as a signal | Temporal gRPC |
| 20 | E11 → E15 Unassigned Deposits | Unassigned deposit reports, return and Posting results | in process |
| 21 | E11 → E16 Write-offs | Write-off Posting results | in process |
| 22 | E12 → E16 | Write-off due | in process |
| 23 | E12 → Status topic | Status change | Kafka |
| 24 | Status topic → E13 Notifier | Status change, on its own consumer group | Kafka |
| 25 | E13 → E14 Postmark Adapter | Email notice with action token | in process |
| 26 | E14 → Postmark | Email | HTTPS |

| Kafka chip | Topic (published by exchange-service) | Topic (consumed by exchange-service) |
|---|---|---|
| custody topics | `custody.transfer-requests.v1` (RequestTransferCommand), `custody.deposit-address-releases.v1` (ReleaseDepositAddressCommand) | `custody.deposit-notifications.v1`, `custody.deposit-dropped-notifications.v1`, `custody.transfer-results.v1` |
| venue topics | `venue-watch-deposit-commands`, `venue-place-order-commands`, `venue-withdraw-commands` | `venue-deposit-watch-status-notifications`, `venue-venue-order-status-notifications`, `venue-withdrawal-status-notifications` |
| ledger topics | `ledger-posting-requests` | `ledger-posting-results` |
| compliance topics | `compliance-deposit-screening-requests`, `compliance-address-screening-requests` | `compliance-deposit-screening-results`, `compliance-address-screening-results` |
| Status topic | `exchange-exchange-status-notifications` | `exchange-exchange-status-notifications` (Notifier group `exchange-service-notifier`) |

venue and ledger topics take the optional `RESOURCE_NAME_PREFIX`. Every consumed topic has a `-dlq` dead-letter topic, read by one dead-letter consumer that logs for an operator (source: `src/main/resources/application.yml`, `application/stream/DeadLetterConsumer.java`).

### Narrative: one sweep

Follow **a sweep request**. The Exchange Workflow (E8) holds a screened, re-checked deposit. It calls a Workflow Activity (E10), a thin adapter that reads the Venue's funding address from venue-service and calls `ExchangeCommandHandler`. The handler, through the Exchange Aggregate (E5), moves the Stage to sweep-triggered and writes a `RequestTransferCommand` to the Exchange Outbox (E12) in the same transaction ([ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md)). After commit, the outbox publishes it to `custody.transfer-requests.v1`, keyed by the Exchange ID, with a reference built from the Exchange ID and the Stage. custody-service sends it and answers on `custody.transfer-results.v1`. The Result Consumers (E11) read the `TransferSettledEvent`, apply it once to the Exchange record and signal the Workflow on Temporal. The Workflow wakes, asks for the Venue credit watch and the sweep's Posting the same way, and so on through conversion and payout. A result that does not come before its timer stops the Exchange for an operator ([ADR-0030](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0030-exchange-workflow-changes-replay-recorded-histories.md) keeps every Workflow change replay-safe).

Each Stage change that changes the Guest-facing Status also writes an `ExchangeStatusChangedEvent` to the outbox. The Notifier (E13) reads it back on its own consumer group, decides whether a notice is due, makes an action token, and sends the email through the Postmark Adapter (E14) ([ADR-0028](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0028-email-notices-go-through-postmarks-http-api.md)). Results with no Workflow to signal are applied by E11 directly: an unassigned deposit's reports and its return go to Unassigned Deposits (E15), a Write-off's Posting result goes to Write-offs (E16), and a result for an Extra deposit that is already closed is applied to its record. When a Workflow raises a loss, the outbox records the Write-off that falls due in E16.

## Exchange Jobs (E19)

Exchange Jobs (E19) is exchange-service's scheduled work. It has one job today, `CreationAttemptCleanupJob`: every 10 minutes it asks the creation limiter to delete the rows of `exchange_creation_attempt` that are past the creation-limit window, so the attempts the Creation Guard (E6) counts stay bounded. ShedLock (`creationAttemptCleanupTask`, in the `shedlock` table) keeps one run across instances. E19 talks to no other container and reads no Kafka topic; its only flow is the delete in the service's own database. Diagram 1 shows it among the inbound adapters; flow 18 is that delete.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| E1 Guest API | Component | observed | `application/controller/guest/GuestController.java`, `GuestExchangeController.java` |
| E2 Ops Console API | Component | observed | `application/controller/ops/*Controller.java` |
| E3 Operator Key Filter | Component | observed | `application/security/OperatorKeyFilter.java` |
| E4 Estimator | Component | observed | `domain/estimate/Estimator.java` (depends on `VenueTermsProvider` and `Margin` only) |
| E5 Exchange Aggregate | Component | observed | `domain/exchange`, `domain/statemachine` |
| E6 Creation Guard | Component | observed | `domain/creationlimit`, `domain/creationpause` |
| E7 Action Tokens | Component | observed | `infrastructure/token`, `infrastructure/db/actiontoken`, `domain/exchange/ActionToken*`, `domain/exchange/ActionCredentials.java`, `domain/notice/ActionLinkReissue*` |
| E8 Exchange Workflow | Component | observed | `infrastructure/workflow/ExchangeWorkflow*` |
| E9 Extra Deposit Workflow | Component | observed | `infrastructure/workflow/ExtraDepositWorkflow*` |
| E10 Workflow Activities | Component | observed | `infrastructure/workflow/*Activities*`, delegating to `domain/exchange/ExchangeCommandHandler.java` |
| E11 Result Consumers | Component | observed | `application/stream/*Consumer.java`; dispatch read in `PostingResultConsumer`, `TransferResultConsumer`, `DepositNotificationConsumer`, `DepositDroppedConsumer` |
| E12 Exchange Outbox | Component | observed | `infrastructure/stream/ExchangeOutboxHandler.java` (starts Workflows, delivers signals, records due Write-offs, publishes to Kafka) |
| E13 Notifier | Component | observed | `domain/notice`, `application/stream/ExchangeStatusNoticeConsumer.java` |
| E14 Postmark Adapter | Component | observed | `infrastructure/client/postmark` |
| E15 Unassigned Deposits | Component | observed | `domain/unassigneddeposit` |
| E16 Write-offs | Component | observed | `domain/writeoff` |
| E17 Operator Audit Trail | Component | observed | `domain/operatoraction` |
| E18 Service Clients | Component | observed | `infrastructure/client/{custody,venue,compliance,ledger}` |
| E19 Exchange Jobs | Component | observed | `application/job/CreationAttemptCleanupJob.java`; schedule `application.schedule.creation-attempt-cleanup` in `application.yml` |
| Ingress forwarding `/v1/guest/**` | Container: platform | observed locally | `local/proxy/nginx.conf` |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
