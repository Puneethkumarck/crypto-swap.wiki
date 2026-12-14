# Level 3: exchange-service components

**Reader:** developers changing exchange-service. **Question:** which component of exchange-service does what, and what does it exchange with the other containers?

exchange-service is the only service that knows what an Exchange is. It has 19 components, too many for one readable diagram, so this file has two:

1. **Guest and Ops side:** the HTTP APIs, creation, and the synchronous calls to the other services.
2. **Workflow side:** the Exchange and Extra Deposit Workflows on Temporal, the outbox, the result consumers, and the notices.

The Exchange Aggregate (E5), the Exchange Outbox (E12) and the Service Clients (E18) appear in both with the same card. Exchange Jobs (E19), the scheduled clean-up of creation attempts, is in neither diagram: each already has 20 nodes, so E19 is described under [Exchange Jobs](#exchange-jobs-e19-not-drawn) and in the elements table. Paths below are relative to `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/`. All components store their data in the service's own MySQL database, `exchange_service`, which is left out of the diagrams.

## Diagram 1: Guest and Ops side

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  ING["Ingress<br/>[Container: platform, nginx locally]<br/>One origin; forwards only public routes"]:::infra
  OP(["Operator<br/>[Persona: internal]<br/>Reviews, recovers and approves"]):::person

  subgraph EXS["exchange-service [Container: Spring Boot]"]
    E1["Guest API<br/>[Component: REST controller]<br/>/v1/guest: assets, pairs, limits, Estimates, create, view, refund address, approval"]:::component
    E3["Operator Key Filter<br/>[Component: Spring Security]<br/>Admits /ops/v1 by operator key hash, names the operator"]:::component
    E2["Ops Console API<br/>[Component: REST controller]<br/>/ops/v1: Exchanges, reviews, recovery, deposits, Write-offs, pause, audit"]:::component
    E4["Estimator<br/>[Component: domain service]<br/>Builds an Estimate from Venue terms and Margin"]:::component
    E6["Creation Guard<br/>[Component: domain service]<br/>Creation limits per keyed IP hash, creation pause"]:::component
    E7["Action Tokens<br/>[Component: domain + infra]<br/>Stores the action secret hash, checks it or a token on every Guest action; reissues links"]:::component
    E5["Exchange Aggregate<br/>[Component: domain model + state machine]<br/>Exchange record, Stage, Status, allowed transitions"]:::component
    E15["Unassigned Deposits<br/>[Component: domain]<br/>Deposits no Exchange holds; return to sender"]:::component
    E16["Write-offs<br/>[Component: domain]<br/>Pending losses an operator approves or rejects"]:::component
    E17["Operator Audit Trail<br/>[Component: domain]<br/>Records each operator action in its change's transaction"]:::component
    E12["Exchange Outbox<br/>[Component: transactional outbox]<br/>After commit: publishes events, starts Workflows, relays Guest and Operator signals, records due Write-offs"]:::component
    E18["Service Clients<br/>[Component: OpenFeign]<br/>Calls to custody, venue, compliance and ledger /internal/v1"]:::component
  end

  CU["custody-service<br/>[Container: Spring Boot]<br/>Deposit Address pool, deposits, transfers"]:::container
  VE["venue-service<br/>[Container: Spring Boot]<br/>Venue terms, funding, Venue Orders, withdrawals"]:::container
  CO["compliance-service<br/>[Container: Spring Boot]<br/>Screening, policy, compliance record"]:::container
  LE["ledger-service<br/>[Container: Spring Boot]<br/>Double-entry Postings and balances"]:::container
  T["Temporal<br/>[Container: workflow engine]<br/>Exchange and Extra Deposit Workflows"]:::infra
  K[("Kafka<br/>[Container: message broker]<br/>Request topics, see diagram 2")]:::infra

  ING <-- "Pair, amount, addresses, action secret / Estimates, Exchange views [HTTP /v1/guest]" --> E1
  OP -- "Orders and reads with the operator key [HTTP /ops/v1, private network]" --> E3
  E3 -- "Admitted request, operator name" --> E2
  E1 -- "Pair and amount" --> E4
  E1 -- "Creation request, keyed IP hash" --> E6
  E1 -- "Action secret or token" --> E7
  E1 -- "New Exchange, Refund Address, approval answer" --> E5
  E18 -- "Venue terms" --> E4
  E18 -- "Deposit Address, address validation, screening decision" --> E5
  E2 -- "Review, recovery and Refund Address orders" --> E5
  E2 -- "Pause or resume" --> E6
  E2 -- "Action link reissue" --> E7
  E2 -- "Return order, Posting retry" --> E15
  E2 -- "Approve, reject, retry" --> E16
  E2 -- "Operator, action, reason" --> E17
  E18 -- "Postings, compliance record" --> E2
  E5 -- "Workflow start, Guest and Operator signals" --> E12
  E15 -- "Return and Posting requests" --> E12
  E16 -- "Write-off Posting request" --> E12
  E12 -- "Start, signal [Temporal gRPC]" --> T
  E12 -- "Request events [Kafka]" --> K
  CU -- "Deposit Address, validation result, network-fee estimate [HTTP /internal]" --> E18
  VE -- "Venue terms, funding address [HTTP /internal]" --> E18
  E18 <-- "Address to screen, review decision, KYC link / screening decision, compliance record [HTTP /internal]" --> CO
  LE -- "Postings of an Exchange [HTTP /internal]" --> E18
```

| Shape / style | Meaning |
|---|---|
| Stadium, grey | Persona |
| Rectangle, teal | Component of exchange-service |
| Rectangle, blue | Neighbouring container we build |
| Amber | Platform container we run but do not write (ingress, Temporal, Kafka) |
| Box titled `exchange-service [Container]` | The container; nesting means *contains* |
| Solid arrow | Data flow, pointing the way the data moves; a read is drawn from the element that answers |
| Two-headed arrow | Both directions; the label reads `out / in` from the left-hand element |
| `[HTTP /internal]` | Synchronous call under `/internal/v1/**`, admitted only by the private network ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `[HTTP /ops/v1, private network]` | Ops Console route, admitted by an operator key ([ADR-0025](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0025-operators-are-admitted-by-a-key-from-configuration.md)) |
| `[Temporal gRPC]` | Workflow start or signal sent to the Temporal server |
| `[Kafka]` | Asynchronous event written through the outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)) |

### Narrative: one creation

Follow **a new Exchange**. The Guest's browser posts a creation through the ingress to the Guest API (E1). The Creation Guard (E6) checks the attempts and open Exchanges for the Guest's keyed IP hash and whether the pair is paused ([ADR-0027](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0027-creation-limits-key-on-a-keyed-hash-of-an-ingress-set-ip.md)). The Estimator (E4) makes a fresh Estimate from venue-service's terms. Through the Service Clients (E18), custody-service validates the addresses, compliance-service screens them, and custody-service reserves a Deposit Address. The Exchange Aggregate (E5) records the Exchange with the action secret's hash and, in the same transaction, writes a Workflow start to the Exchange Outbox (E12). After commit, the outbox starts the Exchange Workflow on Temporal, keyed by the Exchange ID ([ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md)). Later Guest actions (a Refund Address, an approval answer) pass the Action Tokens check (E7) and reach the Workflow the same way, as signals through the outbox.

An Operator's request is admitted by the Operator Key Filter (E3) and handled by the Ops Console API (E2). Each order changes its domain (E5, E6, E15, E16) and writes an Operator Audit Trail (E17) record in the same transaction ([ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md)). A review decision is first recorded in compliance-service. Reads of Postings and the compliance record go straight to ledger-service and compliance-service. A reissued action link is emailed through the Postmark Adapter (E14); that flow, E7 to E14, is not drawn because E14 is in diagram 2.

## Diagram 2: Workflow side

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  T["Temporal<br/>[Container: workflow engine]<br/>Exchange and Extra Deposit Workflows"]:::infra

  subgraph EXW["exchange-service [Container: Spring Boot]"]
    E8["Exchange Workflow<br/>[Component: Temporal Workflow]<br/>One per Exchange: timers, sweep, conversion, payout, refund, cooldown"]:::component
    E9["Extra Deposit Workflow<br/>[Component: Temporal Workflow]<br/>One per Extra deposit: post, screen, return or refund"]:::component
    E10["Workflow Activities<br/>[Component: Temporal Activities]<br/>Thin adapters over the command handler, which writes the Stage and the request event in one transaction"]:::component
    E5["Exchange Aggregate<br/>[Component: domain model + state machine]<br/>Exchange record, Stage, Status, allowed transitions"]:::component
    E12["Exchange Outbox<br/>[Component: transactional outbox]<br/>After commit: publishes events, starts Workflows, relays Guest and Operator signals, records due Write-offs"]:::component
    E11["Result Consumers<br/>[Component: Kafka consumers]<br/>Turn result events into Workflow signals; apply results with no Workflow; dead-letter consumers"]:::component
    E15["Unassigned Deposits<br/>[Component: domain]<br/>Deposits no Exchange holds; return to sender"]:::component
    E16["Write-offs<br/>[Component: domain]<br/>Pending losses an operator approves or rejects"]:::component
    E13["Notifier<br/>[Component: Kafka consumer + domain]<br/>Turns Status changes into email notices"]:::component
    E14["Postmark Adapter<br/>[Component: HTTP client]<br/>Sends notices through Postmark"]:::component
    E18["Service Clients<br/>[Component: OpenFeign]<br/>Calls to custody, venue, compliance and ledger /internal/v1"]:::component
  end

  KCU[("custody topics<br/>[Topic: Kafka]<br/>Transfer requests, address releases; deposits, drops, transfer results")]:::store
  KVE[("venue topics<br/>[Topic: Kafka]<br/>Watch, Venue Order, withdraw commands; their status")]:::store
  KLE[("ledger topics<br/>[Topic: Kafka]<br/>Posting requests and results")]:::store
  KCO[("compliance topics<br/>[Topic: Kafka]<br/>Screening requests and decisions")]:::store
  KST[("Status topic<br/>[Topic: Kafka]<br/>exchange-exchange-status-notifications")]:::store
  CU["custody-service<br/>[Container: Spring Boot]<br/>Deposit Address pool, deposits, transfers"]:::container
  VE["venue-service<br/>[Container: Spring Boot]<br/>Venue terms, funding, Venue Orders, withdrawals"]:::container
  PM["Postmark<br/>[External system: email vendor]<br/>Delivers email notices"]:::external

  E12 -- "Start, signal [Temporal gRPC]" --> T
  T -- "Workflow tasks [Temporal gRPC]" --> E8
  T -- "Workflow tasks [Temporal gRPC]" --> E9
  E8 -- "Activity calls [Temporal]" --> E10
  E9 -- "Activity calls [Temporal]" --> E10
  E10 -- "Stage change" --> E5
  E5 -- "Request event, Status change, in the Stage's transaction" --> E12
  E18 -- "Network-fee estimate, funding address" --> E10
  CU -- "Network-fee estimate [HTTP /internal]" --> E18
  VE -- "Funding address [HTTP /internal]" --> E18
  E12 -- "Transfer requests, address releases [Kafka]" --> KCU
  E12 -- "Watch, Venue Order, withdraw commands [Kafka]" --> KVE
  E12 -- "Posting requests [Kafka]" --> KLE
  E12 -- "Deposit and Refund Address screening requests [Kafka]" --> KCO
  KCU -- "Deposits, drops, transfer results [Kafka]" --> E11
  KVE -- "Credits, fills, withdrawals [Kafka]" --> E11
  KLE -- "Posting results [Kafka]" --> E11
  KCO -- "Screening decisions [Kafka]" --> E11
  E11 -- "Result as a signal [Temporal gRPC]" --> T
  E11 -- "Unassigned deposit reports, return and Posting results" --> E15
  E11 -- "Write-off Posting results" --> E16
  E12 -- "Write-off due" --> E16
  E12 -- "Status change [Kafka]" --> KST
  KST -- "Status change [Kafka, own consumer group]" --> E13
  E13 -- "Email notice with action token" --> E14
  E14 -- "Email [HTTPS]" --> PM
```

| Shape / style | Meaning |
|---|---|
| Rectangle, teal | Component of exchange-service |
| Rectangle, blue | Neighbouring container we build |
| Amber | Platform container (Temporal) |
| Cylinder, green | Kafka topics, grouped by the service on the other side; exact names in the table below |
| Rectangle, dashed border | External system |
| Box titled `exchange-service [Container]` | The container; nesting means *contains* |
| Solid arrow | Data flow, pointing the way the data moves |
| `[Temporal]`, `[Temporal gRPC]` | Workflow task, Activity call or signal through the Temporal server |
| `[Kafka]` | Asynchronous event; exchange-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)) |
| `[HTTP /internal]` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |

| Box | Topic (published by exchange-service) | Topic (consumed by exchange-service) |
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

## Exchange Jobs (E19, not drawn)

Exchange Jobs (E19) is exchange-service's scheduled work. It has one job today, `CreationAttemptCleanupJob`: every 10 minutes it asks the creation limiter to delete the rows of `exchange_creation_attempt` that are past the creation-limit window, so the attempts the Creation Guard (E6) counts stay bounded. ShedLock (`creationAttemptCleanupTask`, in the `shedlock` table) keeps one run across instances. E19 talks to no other container and reads no Kafka topic; its only flow is the delete in the service's own database. It is not drawn because both diagrams are at the 20-node limit.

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
| E19 Exchange Jobs | Component (not drawn) | observed | `application/job/CreationAttemptCleanupJob.java`; schedule `application.schedule.creation-attempt-cleanup` in `application.yml` |
| Ingress forwarding `/v1/guest/**` | Container: platform | observed locally | `local/proxy/nginx.conf` |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
