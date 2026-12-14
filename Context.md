# Context view

**Question:** what is crypto-swap's logical structure: who and what does it talk to, which runtimes own which responsibility and data, and what are they made of?

**State:** current, read from the code on 2026-12-14 (discovery of an existing system). Every element is tagged `observed` with its source file, or `assumed`.

## Levels and audiences

| Level | File | Shows | Reader |
|---|---|---|---|
| 1 System context | [l1-system-context.md](Context-L1-System-Context) | crypto-swap as one box, personas, external systems | Management and anyone new: who uses it, what it depends on |
| 2 Containers | [l2-containers.md](Context-L2-Containers) | The website, five services, their databases, Kafka, Temporal, the ingress | Technical leads: ownership and service boundaries |
| 3 Components | [l3-website.md](Context-L3-Website) | website | Developers of the website |
| 3 Components | [l3-exchange-service.md](Context-L3-Exchange-Service) | exchange-service, in two diagrams: Guest and Ops side, Workflow side | Developers of exchange-service |
| 3 Components | [l3-custody-service.md](Context-L3-Custody-Service) | custody-service | Developers of custody-service |
| 3 Components | [l3-venue-service.md](Context-L3-Venue-Service) | venue-service | Developers of venue-service |
| 3 Components | [l3-ledger-service.md](Context-L3-Ledger-Service) | ledger-service | Developers of ledger-service |
| 3 Components | [l3-compliance-service.md](Context-L3-Compliance-Service) | compliance-service | Developers of compliance-service |
| Catalogue | [component-map.md](Context-Component-Map) | Every component with its canonical name and ID, every Kafka topic, every internal route | Everyone: the names every other view uses |

## Map

![Map of the containers in four layers: website; exchange-service; custody-, venue-, ledger- and compliance-service; and Kafka underneath](img/ctx_readme.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Each box here | A container we build; each has its own level 3 file. Kafka is the platform container |
| Kafka at the bottom | Both exchange-service and the domain services use it: requests go down, results come back up |

The table lists the main flows between containers from the element that starts the call, as level 2 does; the level 3 tables list each flow the way its data moves.

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | website → exchange-service | `/v1/guest` requests | HTTPS via ingress |
| 2 | exchange-service → custody-service | Deposit Address, address checks, fees | HTTP `/internal` |
| 3 | exchange-service → venue-service | Venue terms, funding address | HTTP `/internal` |
| 4 | exchange-service → compliance-service | Screening, review records | HTTP `/internal` |
| 5 | exchange-service → ledger-service | Postings for Ops | HTTP `/internal` |
| 6 | exchange-service ↔ Kafka | Requests out, results in | Kafka |
| 7 | Kafka ↔ custody-service | Requests in, results out | Kafka |
| 8 | Kafka ↔ venue-service | Requests in, results out | Kafka |
| 9 | Kafka ↔ ledger-service | Requests in, results out | Kafka |
| 10 | Kafka ↔ compliance-service | Requests in, results out | Kafka |

## Narrative

Start at level 1 for who uses crypto-swap and which vendors it depends on. Level 2 shows that exchange-service is the only service that knows what an Exchange is, and that custody-service, venue-service and compliance-service each wrap one vendor while ledger-service is the audit boundary for money ([ADR-0008](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0008-monorepo-of-five-hexagonal-services.md)). Each level 3 file follows one piece of data through one container: the action secret through the website, a new Exchange and a sweep request through exchange-service, a deposit through custody-service, an Exchange's coins through venue-service, one Posting through ledger-service, and a screening decision through compliance-service.

## Trace

Each functional system action to the component that performs it; each user action to the component the user acts through, or `outside system`; each data element to the flow that carries it or the component that stores it; each persona to its functional user. Component IDs are from [component-map.md](Context-Component-Map). Functional files are in [../functional](Functional).

### Personas

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Guest | functional, domain.md | Guest | l1, l3-website | matched |
| Delegate | functional, domain.md | Delegate (planned) | l1 | matched |
| Operator | functional, domain.md | Operator | l1, l2, l3-exchange-service | matched |
| Sender (of an Unassigned deposit) | functional P5, domain.md | none: reaches crypto-swap only through the blockchain | l1 | open |

### P1 Get an Estimate

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Open the exchange form (user action) | P1 | W1 Exchange Form | l3-website | matched |
| List supported Assets and pairs (system action) | P1 | E1 Guest API | l3-exchange-service | matched |
| Pick a pair and enter an amount on either side (user action) | P1 | W1 Exchange Form | l3-website | matched |
| Get Venue terms for the pair (system action) | P1 | V1 Internal Venue API, V5 Binance Adapter, via E18 Service Clients | l3-venue-service, l3-exchange-service | matched |
| Build the Estimate with the Margin in the rate (system action) | P1 | E4 Estimator | l3-exchange-service | matched |
| Read the Estimate and the limits (user action) | P1 | W1 Exchange Form | l3-website | matched |
| Assets and pairs (data) | P1 | Flow E1 to W5 `[HTTPS /v1/guest]` | l3-website, l3-exchange-service | matched |
| Pair and amount (data) | P1 | Flow W1 to W5 to E1 to E4 | l3-website, l3-exchange-service | matched |
| Venue terms: price, limits, Venue fee, network fee (data) | P1 | Flow V1 to E18 `[HTTP /internal]`, E18 to E4 | l3-venue-service, l3-exchange-service | matched |
| Margin (data) | P1 | Stored as configuration of E4 (`EstimateProperties`) | l3-exchange-service | matched |
| Estimate with minimum and maximum (data) | P1 | Flow E1 to W5 to W1 | l3-website | matched |

### P2 Create an Exchange

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Give Recipient Address, optional Refund Address and email (user action) | P2 | W1 Exchange Form | l3-website | matched |
| Review and confirm (user action) | P2 | W1 Exchange Form | l3-website | matched |
| Make the action secret and idempotency key in the browser (system action) | P2 | W1 Exchange Form (browser code) | l3-website | matched |
| Check creation limits and pause (system action) | P2 | E6 Creation Guard | l3-exchange-service | matched |
| Make a fresh Estimate, validate and screen the addresses (system action) | P2 | E4 Estimator; E18 Service Clients to C1 Internal Custody API and O4 Internal Compliance API, O2 Compliance Policy | l3-exchange-service, l3-custody-service, l3-compliance-service | matched |
| Reserve a Deposit Address from the pool (system action) | P2 | C3 Deposit Address Pool through C1 | l3-custody-service | matched |
| Record the Exchange with the secret's hash and start its Workflow (system action) | P2 | E5 Exchange Aggregate, E12 Exchange Outbox, E8 Exchange Workflow | l3-exchange-service | matched |
| Show deposit instructions and the private link; keep the Exchange in this browser (system action) | P2 | W1 Exchange Form, browser local storage | l3-website | matched |
| Save the private link (user action) | P2 | outside system | none | matched |
| Delegate creates with a Minimum Receive (planned) | P2 | none built; would use E1 Guest API (ADR-0006) | l1 | open |
| Recipient Address, Refund Address, email (data) | P2 | Flow W5 to E1 `[HTTPS /v1/guest]`; stored by E5 | l3-website, l3-exchange-service | matched |
| Action secret (data) | P2 | Stored in browser local storage; flow W5 to E1; hash stored by E7 Action Tokens | l3-website, l3-exchange-service | matched |
| Deposit Address (data) | P2 | Stored by C3; flow C1 to E18 `[HTTP /internal]` | l3-custody-service, l3-exchange-service | matched |
| Exchange ID, deadline, amount to send (data) | P2 | Stored by E5 Exchange Aggregate | l3-exchange-service | matched |
| Private link: Exchange ID with the secret in the fragment (data) | P2 | Flow W1 to Guest | l3-website | matched |

### P3 Execute an Exchange

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Send coins from own wallet to the Deposit Address (user action) | P3 | outside system (Guest wallet, blockchain) | l1 | matched |
| Learn of the transfer from the custody vendor and match it to an Exchange (system action) | P3 | C2 BitGo Webhook Receiver, C4 Deposit Tracker, C8 Custody Outbox; E11 Result Consumers | l3-custody-service, l3-exchange-service | matched |
| Record the deposit and wait for confirmations (system action) | P3 | E11 Result Consumers, E8 Exchange Workflow, E10 Workflow Activities, E5 | l3-exchange-service | matched |
| Post the deposit as owed to the Guest (system action) | P3 | E10, E12 to L1 Posting Consumer, L2 Ledger | l3-exchange-service, l3-ledger-service | matched |
| Screen the deposit (system action) | P3 | E12 to O1 Screening Consumers, O2 Compliance Policy, O5 Didit Adapter | l3-compliance-service | matched |
| Check the amount against fresh limits; compare a fresh Estimate with the original (system action) | P3 | E10 Workflow Activities, E4 Estimator, E18 to V1 | l3-exchange-service | matched |
| Approve or decline the new Estimate with the action secret or token (user action) | P3 | W2 Status Page through E1, E7, E5, E12 to E8 | l3-website, l3-exchange-service | matched |
| Get the Venue's funding address (system action) | P3 | E10 to E18 to V1 Internal Venue API | l3-exchange-service, l3-venue-service | matched |
| Sweep the deposit from custody to the Venue (system action) | P3 | E12 to C5 Transfer Executor, C6 BitGo Wallet Adapter | l3-custody-service | matched |
| Wait for the Venue to credit the deposit; post the sweep (system action) | P3 | V2 Deposit Watch; L2 Ledger | l3-venue-service, l3-ledger-service | matched |
| Place Venue Orders and post each fill (system action) | P3 | V3 Venue Order Executor; L2 Ledger | l3-venue-service, l3-ledger-service | matched |
| Withdraw the proceeds less Margin and fees to the Recipient Address (system action) | P3 | V4 Withdrawal Executor | l3-venue-service | matched |
| Post the payout, its network fee and the Margin; Status Finished (system action) | P3 | E10, E5, L2 Ledger | l3-exchange-service, l3-ledger-service | matched |
| Hold the Deposit Address through its cooldown, then release it (system action) | P3 | E8 timer, E12 to C3 Deposit Address Pool | l3-exchange-service, l3-custody-service | matched |
| Follow the Status on the status page or tracker (user action) | P3 | W2 Status Page, W3 Tracker | l3-website | matched |
| Receive the coins in own wallet (user action) | P3 | outside system | l1 | matched |
| Deposit notification (data) | P3 | Topic `custody.deposit-notifications.v1`, C8 to E11 | l3-custody-service, l3-exchange-service | matched |
| Screening decision: proceed, hold or refuse (data) | P3 | Topic `compliance-deposit-screening-results`, O6 to E11 | l3-compliance-service, l3-exchange-service | matched |
| Venue credit (data) | P3 | Topic `venue-deposit-watch-status-notifications` | l3-venue-service | matched |
| Fill: amount, proceeds, Venue fee (data) | P3 | Topic `venue-venue-order-status-notifications` | l3-venue-service | matched |
| Payout: amount, transaction hash, network fee (data) | P3 | Topic `venue-withdrawal-status-notifications` | l3-venue-service | matched |
| Status change (data) | P3 | Topic `exchange-exchange-status-notifications`, E12 to E13 | l3-exchange-service | matched |

### P4 Refund a deposit

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Move the Exchange to its refund Stage (system action) | P4 | E8 Exchange Workflow, E5 | l3-exchange-service | matched |
| Wait in Refund Pending for a Refund Address (system action) | P4 | E8 Exchange Workflow | l3-exchange-service | matched |
| Give a Refund Address with the action secret or token (user action) | P4 | W2 Status Page through E1, E7 | l3-website, l3-exchange-service | matched |
| Screen the Refund Address again (system action) | P4 | E12 to O1, O2, O5 via `compliance-address-screening-requests` | l3-compliance-service | matched |
| Read the network-fee estimate and work out the refund amount (system action) | P4 | E10 to E18 to C1 Internal Custody API | l3-exchange-service, l3-custody-service | matched |
| Send the refund from custody, or from the holding wallet (system action) | P4 | C5 Transfer Executor | l3-custody-service | matched |
| Post the refund and its network fee; Status Refunded (system action) | P4 | L1, L2 Ledger | l3-ledger-service | matched |
| Receive the refund in own wallet (user action) | P4 | outside system | l1 | matched |
| Move the deposit to the holding wallet and release the Deposit Address (system action) | P4 | E8 Exchange Workflow timer, E10 (`HoldingActivities`), C5, C3 | l3-exchange-service, l3-custody-service | matched |
| Hold the Deposit Address through its cooldown, then release it (system action) | P4 | E8 timer, E12 to C3 Deposit Address Pool | l3-exchange-service, l3-custody-service | matched |
| Refund Address held for an operator after the move | P4 | E5, E2 (release in P7) | l3-exchange-service | matched |
| Refund Address (data) | P4 | Flow W5 to E1; stored by E5 | l3-website, l3-exchange-service | matched |
| Address screening decision (data) | P4 | Topic `compliance-address-screening-results` | l3-compliance-service | matched |
| Refund transfer (data) | P4 | Topic `custody.transfer-results.v1` | l3-custody-service | matched |

### P5 Handle late, Extra, Cooldown and Unassigned deposits

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Sort the deposit by address, Asset and the Exchange's Stage (system action) | P5 | C4 Deposit Tracker (Exchange ID from the address reservation), E11 Result Consumers, E5 | l3-custody-service, l3-exchange-service | matched |
| Record an Unassigned deposit (system action) | P5 | E11 Result Consumers, E15 Unassigned Deposits | l3-exchange-service | matched |
| Post it as owed to unknown senders once confirmed (system action) | P5 | E15, E12 to L1, L2 Ledger (`OWED_TO_UNKNOWN_SENDERS`) | l3-exchange-service, l3-ledger-service | matched |
| Screen the destination, send the deposit less its fee, post the return (system action) | P5 | E15, E18 to O4 `[HTTP /internal]`; C5; L2 | l3-exchange-service, l3-compliance-service, l3-custody-service | matched |
| Record the Extra deposit, start its own Workflow, post it as owed to the Guest (system action) | P5 | E5, E12, E9 Extra Deposit Workflow, L2 | l3-exchange-service | matched |
| Screen the Cooldown deposit (system action) | P5 | E9, E10 to O1, O2 | l3-exchange-service, l3-compliance-service | matched |
| Screen the Refund Address on file again and refund the deposit (system action) | P5 | E9, E10, O2, C5 | l3-exchange-service, l3-custody-service | matched |
| Wait in Refund Pending for a Refund Address (system action) | P5 | E9 Extra Deposit Workflow timers | l3-exchange-service | matched |
| Move the deposit to the holding wallet and release the Deposit Address (system action) | P5 | E9 Extra Deposit Workflow (`ExtraDepositStepper`), E10, C5, C3 | l3-exchange-service, l3-custody-service | matched |
| Refund from the holding wallet once the Operator releases the address (system action) | P5 | E10, C5 Transfer Executor | l3-custody-service | matched |
| Restart the Deposit Address cooldown (system action) | P5 | E8 Exchange Workflow | l3-exchange-service | matched |
| Give a Refund Address on the status page (user action) | P5 | W2 Status Page | l3-website | matched |
| Receive the returned coins (user action) | P5 | outside system | l1 | matched |
| Unassigned deposit (data) | P5 | Stored by E15 | l3-exchange-service | matched |
| Claim on the holding wallet, never expires (data) | P5 | Stored by E5; balance in L2 Ledger (`OWED_TO_GUESTS`) | l3-exchange-service, l3-ledger-service | matched |

### P6 Notify the Guest

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Publish the Status change (system action) | P6 | E12 Exchange Outbox | l3-exchange-service | matched |
| Decide which notice is due from the Exchange's own Status (system action) | P6 | E13 Notifier | l3-exchange-service | matched |
| Make an action token for a notice that asks for an answer (system action) | P6 | E13 Notifier with E7 Action Tokens | l3-exchange-service | matched |
| Compose and send the email through the email vendor (system action) | P6 | E13, E14 Postmark Adapter | l3-exchange-service | matched |
| Open the link in the email (user action) | P6 | outside system (mail client), then W2 Status Page | l3-website | matched |
| Status webhooks to a Delegate (planned) | P6 | none built | none | open |
| Status change (data) | P6 | Topic `exchange-exchange-status-notifications` | l3-exchange-service | matched |
| Action token (data) | P6 | Hash stored by E7; flow E13 to E14 to Postmark | l3-exchange-service | matched |
| Email notice (data) | P6 | Flow E14 to Postmark `[HTTPS]` | l3-exchange-service | matched |

### P7 Operate

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Admit the operator by key hash and name them (system action) | P7 | E3 Operator Key Filter | l3-exchange-service | matched |
| Find the Exchange; read its Postings and compliance record (user action) | P7 | E2 Ops Console API; E18 to L3, O4 | l3-exchange-service, l3-ledger-service, l3-compliance-service | matched |
| List Unassigned deposits, Write-offs and pauses (user action) | P7 | E2 Ops Console API, E15, E16, E6 | l3-exchange-service | matched |
| Decide the review: release or refund; link a KYC document (user action) | P7 | E2, E5; E18 to O4, O3 Compliance Review | l3-exchange-service, l3-compliance-service | matched |
| Record the decision in the compliance record (system action) | P7 | O3 Compliance Review | l3-compliance-service | matched |
| Order a retry, or a return of the deposit from the Venue (user action) | P7 | E2, E5, E12 to E8 | l3-exchange-service | matched |
| Give a Refund Address or release one the Guest gave (user action) | P7 | E2, E5 | l3-exchange-service | matched |
| Have a new action link emailed to the Guest (user action) | P7 | E2, E7 Action Tokens, E14 Postmark Adapter | l3-exchange-service | matched |
| Return or close an Extra deposit; return an Unassigned deposit (user action) | P7 | E2, E5, E15 | l3-exchange-service | matched |
| Decide a held Cooldown deposit: refund, keep or screen again; record the report (user action) | P7 | E2, E5; E18 to O3 | l3-exchange-service, l3-compliance-service | matched |
| Release or refuse a late Refund Address (user action) | P7 | E2, E5 | l3-exchange-service | matched |
| Approve or reject a pending Write-off (user action) | P7 | E2, E16 Write-offs | l3-exchange-service | matched |
| Post the approved loss to LOSSES (system action) | P7 | E16, E12 to L1, L2 Ledger | l3-ledger-service | matched |
| Pause or resume creation for all pairs or one pair (user action) | P7 | E2, E6 Creation Guard | l3-exchange-service | matched |
| Record the operator action with the change (system action) | P7 | E17 Operator Audit Trail | l3-exchange-service | matched |
| Operator's client | P7 | none in the repository | none | open |
| Review decision (data) | P7 | Flow E18 to O4 `[HTTP /internal]`; stored by O3 | l3-compliance-service | matched |
| Write-off (data) | P7 | Stored by E16 | l3-exchange-service | matched |
| Creation pause (data) | P7 | Stored by E6 | l3-exchange-service | matched |
| Operator action record (data) | P7 | Stored by E17 | l3-exchange-service | matched |

### Components with no functional action

Every component of level 3 is reached by at least one row above, except these, which serve the others:

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| W4 Information Pages | l3-website | domain.md, "information-pages supports P1 and P2" | functional | matched |
| C7 Custody Jobs | l3-custody-service | Keeps "Learn of the transfer" working (webhook registration) | functional P3 | matched |
| E19 Exchange Jobs | l3-exchange-service (diagram 1, the elements table and its own section) | Keeps "Check creation limits and pause" working: deletes creation attempts past the window | functional P2 | matched |
| C6, V5, O5 vendor adapters | l3 files | The system actions that reach a vendor | functional P3, P4 | matched |
| C8, V6, L4, O6 outboxes | l3 files | The result data elements of P3 and P4 | functional P3, P4 | matched |
| L3 balances route | l3-ledger-service | none: no caller in v1 | none | open |
| C1 pool-level route | l3-custody-service | none: no caller in v1 | none | open |

## Corrections made to the component map

The level 3 work checked [component-map.md](Context-Component-Map) against the code. Its "Corrections from the level 3 review" section lists each change in two groups. Found while writing the level 3 views: the Estimate's network fee comes from Venue terms; the Exchange Outbox also delivers signals and records due Write-offs; the pool-level and balances routes have no caller; and several sources were widened. Made after the cards were written, and then carried into them: the creation-attempt cleanup job belongs to E19 Exchange Jobs, not the Creation Guard; Action Tokens also store the secret's hash; the Workflow Activities are thin adapters over `ExchangeCommandHandler`; the Result Consumers also apply results with no Workflow; the Deposit Tracker, not the webhook receiver, checks the BitGo signature; and the Tracker also takes a private link.

## Open questions

Confirm with developers:

1. **Webhook path in production.** ADR-0017 says the ingress forwards `/webhooks/{vendor}/**` to custody-service. The repository's only ingress config, `local/proxy/nginx.conf`, forwards `/v1/` and `/` only; in the sandbox BitGo reaches custody-service's port through a tunnel. The Ingress-to-C2 flow is `assumed` until a deployment config exists.
2. **Unused routes.** `GET /internal/v1/deposit-address-pools/{asset}` and `GET /internal/v1/balances` are served and have client methods, but nothing calls them. Are they for a future Ops screen or monitoring, or should they go?
3. **Operator's client.** No Ops Console screen is in this repository. What does the Operator use to call `/ops/v1/**`?
4. **Delegate.** Planned (ADR-0006). Which component would send Status webhooks: the Notifier (E13), or a new consumer of the Status topic?
5. **Sender of an Unassigned deposit.** How does the Operator learn where to return it? Not modelled.
6. **Flow direction at level 2.** Level 2 lists its `/internal` HTTP flows from the caller, labelled with what is asked for. Level 3 lists each flow the way its data moves, so a read runs from the service that answers. Should level 2's flow table be changed to match?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
