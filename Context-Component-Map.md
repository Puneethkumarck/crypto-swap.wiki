# Component map

The flat catalogue of every component, with its canonical name. **Every other view uses these names exactly.** Each row is `observed` in the source path given (paths relative to `<service>/<service>/src/main/java/com/cryptoswap/<service>/`, or to `website/src/`).

## Components

| ID | Component | Container | Type: technology | Responsibility | Source |
|---|---|---|---|---|---|
| W1 | Exchange Form | website | Component: React page | Pick pair and amount, show Estimate, collect addresses, make the action secret, create the Exchange | `exchange/`, `app/page.tsx` |
| W2 | Status Page | website | Component: React page | Show one Exchange's Status, Deposit Address, approval and refund forms | `exchange-status/`, `app/exchanges/[exchangeId]` |
| W3 | Tracker | website | Component: React page | Look up an Exchange by its Exchange ID or private link | `tracker/`, `app/track` |
| W4 | Information Pages | website | Component: React pages | How it works, FAQ, terms, privacy, AML/KYC, support | `site/`, `app/*` |
| W5 | Guest API Client | website | Component: generated TypeScript | Typed calls to `/v1/guest/**`, generated from the OpenAPI document | `api/` |
| E1 | Guest API | exchange-service | Component: REST controller | `/v1/guest/**`: assets, pairs, limits, Estimates, create, view, refund address, approval | `application/controller/guest` |
| E2 | Ops Console API | exchange-service | Component: REST controller | `/ops/v1/**`: Exchanges, reviews, recovery, Extra, Cooldown and Unassigned deposits, Write-offs, creation pause, audit | `application/controller/ops` |
| E3 | Operator Key Filter | exchange-service | Component: Spring Security | Admits `/ops/v1/**` by operator key hash and names the operator (ADR-0025) | `application/security` |
| E4 | Estimator | exchange-service | Component: domain service | Builds an Estimate from Venue terms (which carry the network fee) and Margin | `domain/estimate` |
| E5 | Exchange Aggregate | exchange-service | Component: domain model + state machine | Exchange record, Stage, Stage-to-Status, allowed transitions | `domain/exchange`, `domain/statemachine` |
| E6 | Creation Guard | exchange-service | Component: domain service | Creation limits per keyed IP hash and the creation pause (ADR-0027) | `domain/creationlimit`, `domain/creationpause` |
| E7 | Action Tokens | exchange-service | Component: domain + infra | Stores the action secret hash and checks it on every Guest action; reissues action links (ADR-0009) | `infrastructure/token` (generator), `infrastructure/db/actiontoken`, `domain/exchange/ActionToken*`, `domain/exchange/ActionCredentials`, `domain/notice/ActionLinkReissue*` |
| E8 | Exchange Workflow | exchange-service | Component: Temporal Workflow | One per Exchange, ID = Exchange ID: waits, timers, sweep, conversion, payout, refund, cooldown (ADR-0005) | `infrastructure/workflow/ExchangeWorkflow*` |
| E9 | Extra Deposit Workflow | exchange-service | Component: Temporal Workflow | One per Extra deposit: post, screen, return or refund | `infrastructure/workflow/ExtraDepositWorkflow*` |
| E10 | Workflow Activities | exchange-service | Component: Temporal Activities | Thin Temporal adapters: call the domain command handler, which writes the Stage and the request event in one transaction (ADR-0024); two make synchronous reads (venue terms, funding address) | `infrastructure/workflow/*Activities*`, `domain/exchange/ExchangeCommandHandler` |
| E11 | Result Consumers | exchange-service | Component: Kafka consumers | Turn result events into Workflow signals; apply results with no Workflow directly (Unassigned deposits, Write-offs, closed Extra deposits); open Extra deposit records; dead-letter consumers | `application/stream` |
| E12 | Exchange Outbox | exchange-service | Component: transactional outbox | After commit: publishes events keyed by Exchange ID, starts Workflows, delivers Guest and Operator signals to them, records Write-offs that fall due | `infrastructure/stream` |
| E13 | Notifier | exchange-service | Component: Kafka consumer + domain | Turns Status changes into email notices | `domain/notice`, `ExchangeStatusNoticeConsumer` |
| E14 | Postmark Adapter | exchange-service | Component: HTTP client | Sends notices through Postmark (ADR-0028) | `infrastructure/client/postmark` |
| E15 | Unassigned Deposits | exchange-service | Component: domain | Deposits no Exchange holds; return to sender | `domain/unassigneddeposit` |
| E16 | Write-offs | exchange-service | Component: domain | Pending losses that an operator approves or rejects (ADR-0031) | `domain/writeoff` |
| E17 | Operator Audit Trail | exchange-service | Component: domain | Records each operator action in its change's transaction (ADR-0026) | `domain/operatoraction` |
| E18 | Service Clients | exchange-service | Component: OpenFeign | Calls to custody, venue, compliance and ledger `/internal/v1/**` | `infrastructure/client/{custody,venue,compliance,ledger}` |
| E19 | Exchange Jobs | exchange-service | Component: scheduled job | `CreationAttemptCleanupJob` deletes old creation attempts; ShedLock keeps one run across instances | `application/job` |
| C1 | Internal Custody API | custody-service | Component: REST controller | Reserve Deposit Address, pool level, address validation, network fees | `application/controller/{depositaddress,address,networkfee}`, `domain/address` |
| C2 | BitGo Webhook Receiver | custody-service | Component: REST controller | `/webhooks/bitgo/transfers`; passes the raw body to the Deposit Tracker, which checks the signature | `application/controller/webhook` |
| C3 | Deposit Address Pool | custody-service | Component: domain + consumer | Slots per Asset, reservation claim, cooldown, release (ADR-0020) | `domain/depositaddress`, `ReleaseDepositAddressConsumer` |
| C4 | Deposit Tracker | custody-service | Component: domain | Checks the webhook signature, fetches the transfer from BitGo and emits deposit and dropped notifications; passes an outgoing send to the Transfer Executor; keeps the transfer webhooks registered | `domain/deposit`, `domain/webhook` |
| C5 | Transfer Executor | custody-service | Component: domain + consumer | Sends sweeps, refunds and returns under a claim (ADR-0022) | `domain/transfer`, `RequestTransferConsumer` |
| C6 | BitGo Wallet Adapter | custody-service | Component: HTTP client | BitGo Express calls | `infrastructure/client/bitgo` |
| C7 | Custody Jobs | custody-service | Component: scheduled jobs | Webhook reconciliation, overdue-confirmation alert | `application/job` |
| C8 | Custody Outbox | custody-service | Component: transactional outbox | Publishes deposit and transfer events | `infrastructure/stream` |
| V1 | Internal Venue API | venue-service | Component: REST controller | Venue terms (`/internal/v1/quotes`), funding addresses | `application/controller/{quote,funding}`, `domain/{quote,funding}` |
| V2 | Deposit Watch | venue-service | Component: domain + job | Watches the Venue for a swept deposit to be credited | `domain/depositwatch`, `DepositCreditPollJob` |
| V3 | Venue Order Executor | venue-service | Component: domain + consumer | Places and follows Venue Orders under a claim | `domain/venueorder` |
| V4 | Withdrawal Executor | venue-service | Component: domain + consumer + job | Withdraws to the Recipient Address, follows to confirmation | `domain/withdrawal`, `WithdrawalConfirmationPollJob` |
| V5 | Binance Adapter | venue-service | Component: HTTP client | Binance REST calls | `infrastructure/client/binance` |
| V6 | Venue Outbox | venue-service | Component: transactional outbox | Publishes settled events | `infrastructure/stream` |
| L1 | Posting Consumer | ledger-service | Component: Kafka consumer | Applies posting requests once per reference | `application/stream/posting` |
| L2 | Ledger | ledger-service | Component: domain | Balanced double-entry Postings and account balances | `domain/posting` |
| L3 | Internal Ledger API | ledger-service | Component: REST controller | Read an Exchange's Postings and balances | `application/controller` |
| L4 | Ledger Outbox | ledger-service | Component: transactional outbox | Publishes posting results | `infrastructure/stream` |
| O1 | Screening Consumers | compliance-service | Component: Kafka consumers | Deposit and address screening requests | `application/stream` |
| O2 | Compliance Policy | compliance-service | Component: domain | Proceed, hold or refuse from the screening result | `domain/screening` |
| O3 | Compliance Review | compliance-service | Component: domain | Operator review decisions, KYC document references | `domain/review` |
| O4 | Internal Compliance API | compliance-service | Component: REST controller | Recipient Address screening, compliance record | `application/controller` |
| O5 | Didit Adapter | compliance-service | Component: HTTP client | Didit screening calls | `infrastructure/client/didit` |
| O6 | Compliance Outbox | compliance-service | Component: transactional outbox | Publishes screening decisions | `infrastructure/stream` |

## Kafka topics

| Topic | Producer | Consumer | Event |
|---|---|---|---|
| `custody.deposit-notifications.v1` | custody-service | exchange-service | DepositNotification |
| `custody.deposit-dropped-notifications.v1` | custody-service | exchange-service | DepositDroppedNotification |
| `custody.transfer-requests.v1` | exchange-service | custody-service | RequestTransferCommand |
| `custody.transfer-results.v1` | custody-service | exchange-service | TransferSettledEvent |
| `custody.deposit-address-releases.v1` | exchange-service | custody-service | ReleaseDepositAddressCommand |
| `venue-watch-deposit-commands` | exchange-service | venue-service | WatchDepositCommand |
| `venue-deposit-watch-status-notifications` | venue-service | exchange-service | DepositCreditedEvent |
| `venue-place-order-commands` | exchange-service | venue-service | PlaceVenueOrderCommand |
| `venue-venue-order-status-notifications` | venue-service | exchange-service | VenueOrderSettledEvent |
| `venue-withdraw-commands` | exchange-service | venue-service | WithdrawCommand |
| `venue-withdrawal-status-notifications` | venue-service | exchange-service | WithdrawalSettledEvent |
| `ledger-posting-requests` | exchange-service | ledger-service | PostingRequestedEvent |
| `ledger-posting-results` | ledger-service | exchange-service | PostingProcessedEvent |
| `compliance-deposit-screening-requests` | exchange-service | compliance-service | DepositScreeningRequest |
| `compliance-deposit-screening-results` | compliance-service | exchange-service | DepositScreeningDecision |
| `compliance-address-screening-requests` | exchange-service | compliance-service | AddressScreeningRequest |
| `compliance-address-screening-results` | compliance-service | exchange-service | AddressScreeningDecision |
| `exchange-exchange-status-notifications` | exchange-service | exchange-service (Notifier) | ExchangeStatusChangedEvent |

venue-service and ledger-service topics carry an optional `RESOURCE_NAME_PREFIX`. Every consumer binding has a dead-letter topic (`-dlq` or `-dlt`) and a dead-letter consumer that logs for an operator.

## Synchronous internal routes

| Route | Served by | Called by | Purpose |
|---|---|---|---|
| `PUT /internal/v1/exchanges/{exchangeId}/deposit-address` | custody-service | exchange-service | Reserve a Deposit Address |
| `GET /internal/v1/deposit-address-pools/{asset}` | custody-service | none in v1 (the client has the method; no main code calls it) | Pool level |
| `POST /internal/v1/address-validations` | custody-service | exchange-service | Validate a Recipient or Refund Address |
| `GET /internal/v1/network-fees/{asset}` | custody-service | exchange-service | Network-fee estimate for a refund, a return or a holding move (the Estimate's network fee comes from venue-service) |
| `GET /internal/v1/quotes` (`VenueRoutes.QUOTES`) | venue-service | exchange-service | Venue terms for an Estimate |
| `GET /internal/v1/funding-addresses` (`VenueRoutes.FUNDING_ADDRESSES`) | venue-service | exchange-service | Where to sweep |
| `POST /internal/v1/screenings/recipient-address` | compliance-service | exchange-service | Screen the Recipient and Refund Address at creation, and the destination of an operator's return |
| `GET /internal/v1/compliance-records/{exchangeId}`, `POST .../review-decisions`, `POST .../kyc-documents` | compliance-service | exchange-service | Ops reads and decisions |
| `GET /internal/v1/exchanges/{exchangeId}/postings` | ledger-service | exchange-service | Ops reads |
| `GET /internal/v1/balances` | ledger-service | none in v1 (the client has the method; no main code calls it) | Balances |

## Corrections from the level 3 review (2026-12-14)

Checked against the code while writing the level 3 views:

- E4: the Estimate's network fee comes inside venue-service's Venue terms (`VenueQuoteMapper`), not from custody-service.
- E7: sources widened to the token ports in `domain/exchange`.
- E12: the outbox also delivers Guest and Operator signals to Workflows and records Write-offs that fall due (`ExchangeOutboxHandler`).
- C1, C3, C4, V1: sources widened to the domain packages and consumers they use; C4 also passes outgoing sends to C5 (`TransferNoticeService`).
- Routes: the pool-level and balances routes are served but nothing calls them in v1; the custody network-fee route is used for refunds, returns and holding moves; the screening route also screens the Refund Address and return destinations; venue routes written out.

Later corrections, made after the level 3 cards were written; the cards were then brought into line with these rows:

- E6, E19: the creation-attempt cleanup job (`CreationAttemptCleanupJob`) and exchange-service's `shedlock` table belong to E19 Exchange Jobs. E6 Creation Guard keeps the creation limits and the creation pause only.
- E7: also stores the action secret hash, not only checks it.
- E10: the Activities are thin adapters; `domain/exchange/ExchangeCommandHandler` writes the Stage and the request event in one transaction.
- E11: also applies results that have no Workflow (Unassigned deposits, Write-offs, closed Extra deposits) and opens Extra deposit records.
- C2, C4: the receiver passes the raw body and the signature header on; the Deposit Tracker checks the signature (`TransferNoticeService`) and keeps the transfer webhooks registered (`TransferWebhookService`).
- W3: the Tracker also accepts a pasted private link (`website/src/tracker/ExchangeTracker.tsx`).

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
