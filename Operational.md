# Operational view

**Question:** how does crypto-swap carry out each functional process in practice? Which component does each step, which data passes between them, and over which transport?

**Audience:** engineers and operators who change, run or support the system, and reviewers who check that the functional, context and information views agree. Product readers can follow the overview and the swimlane; the sequence diagrams are for engineers.

**State:** current, read from the code and specs on 2026-12-14. Every lane and participant uses a name from the [component map](Context-Component-Map), and every topic its real name. Processes come from the [functional view](Functional).

**Notation.** The overview and the swimlane are boards: rows are lanes, cards sit left to right, and nothing is joined by arrows; the table under each says what passes between them. Each use case under [sequences/](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture/operational/sequences) is a sequence of numbered step bars between lanes grouped by layer, with a legend and the step details under each diagram. Diagrams are built from the specs in [diagrams/](Diagrams). Message transports are `[HTTP]` (public or ops route), `[HTTP /internal]` (private-network route, ADR-0017), `[HTTPS]` (vendor API), `[Kafka topic]` (through the sender's outbox, ADR-0014) and `[Temporal]` (Workflow start, signal or Activity, ADR-0024).

## Overview: use cases linked by the data they hand each other

![Map of the 21 use cases in lanes by functional process, coloured by who drives them](img/ops_readme_1.svg)

| Notation | Meaning |
|---|---|
| Card in this map | One use case; the label on it is its number. The map has no single order, so its cards carry no step number |
| Column | In P1 to P5, roughly where the use case falls in an Exchange's life, left to right. In P6, P7 and the cross-cutting lane, placement carries no order |
| Blue card | Use case the system drives |
| Yellow card | Use case an Operator drives |
| Grey card | Outside crypto-swap |
| Row | A lane: the functional process (P1 to P7) the use case implements, what lies outside, or the cross-cutting use case |

| From | Hands over | To |
|---|---|---|
| UC-01 Get an Estimate | Estimate | UC-02 |
| UC-20 Pause Exchange creation | Paused scope | UC-02 |
| UC-02 Create an Exchange | Exchange ID, Deposit Address, deadline | UC-04 |
| Guest wallet and blockchain networks | Deposit transfer | UC-04 |
| UC-04 Receive a deposit | Confirmed, posted deposit | UC-05 |
| UC-05 Screen a deposit | Proceed decision | UC-06 |
| UC-05 Screen a deposit | Hold decision | UC-17 |
| UC-17 Review a held Exchange | Release or refund decision | UC-06 |
| UC-06 Re-check and approve | Amount cleared for the sweep | UC-07 |
| UC-07 Sweep to the Venue | Venue credit | UC-08 |
| UC-08 Convert on the Venue | Proceeds less Venue fees | UC-09 |
| UC-09 Pay out | Payout coins | Guest wallet and blockchain networks |
| UC-06 Re-check and approve | Refund reason | UC-10 |
| UC-10 Refund a deposit | Refund coins | Guest wallet and blockchain networks |
| UC-02 Create an Exchange | Deposit deadline | UC-11 |
| UC-09 Pay out | Payout posted, cooldown start | UC-11 |
| UC-10 Refund a deposit | Refund posted, cooldown start | UC-11 |
| UC-04 Receive a deposit | Transfer the Exchange did not take | UC-13 |
| UC-13 Handle an extra deposit | Cooldown record | UC-14 |
| UC-04 Receive a deposit | Deposit with no Exchange ID | UC-15 |
| UC-07 Sweep to the Venue | Stopped step | UC-18 |
| UC-18 Recover a stopped Exchange | Retry, return or refund order | UC-10 |
| UC-10 Refund a deposit | Shortfall or drop loss | UC-19 |
| UC-13 Handle an extra deposit | Drop after return | UC-19 |
| UC-15 Return an unassigned deposit | Drop after return | UC-19 |
| UC-04 Receive a deposit | Status change | UC-12 |
| UC-12 Notify the Guest | Action token | UC-03 |
| UC-21 Post to the Ledger | Posting results | UC-16 |

UC-21 serves every use case that posts: the Exchange Workflow, the Extra Deposit Workflow, Unassigned Deposits and Write-offs all publish to `ledger-posting-requests` and read `ledger-posting-results`. The table lists only one of those hand-overs. Likewise every Status change, not only UC-04's, reaches UC-12 and UC-03.

## Swimlane: Execute an Exchange, main route

The route where the deposit is screened clear, the fresh Estimate is within 2%, and conversion and payout succeed.

![Swimlane of the main route of an Exchange across the Guest, website and five services, as 18 numbered cards](img/ops_readme_2.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| Card without a number (venue-service, Estimate column) | Reference data that card 3 reads |
| `START`, `FINISH`, `DECISION`, `DATA` | Start and finish of the route; a decision, of which only the main-route answer is shown; data at rest in the lane's own database |
| Column header | Phase of the route |

| From card | Hands over, transport | To card |
|---|---|---|
| 1 Pick pair and amount | Pair, amount | 2 Exchange Form |
| 2 Exchange Form | Estimate request [HTTP /v1/guest] | 3 Build Estimate |
| Quote venue terms (venue-service) | Venue terms [HTTP /internal], reference data | 3 Build Estimate |
| 3 Build Estimate | Estimate | 4 Give addresses and email |
| 4 Give addresses and email | Addresses, email | 2 Exchange Form |
| 2 Exchange Form | Create request, action secret [HTTP /v1/guest] | 5 Create Exchange |
| 5 Create Exchange | Exchange ID [HTTP /internal] | 6 Reserve Deposit Address |
| 5 Create Exchange | Exchange, Stage, outbox rows | Data card in exchange-service (`exchange_service` database) |
| 6 Reserve Deposit Address | Deposit Address | 7 Status Page |
| 7 Status Page | Deposit Address shown | 8 Send coins |
| 8 Send coins | Transfer, reported by BitGo | 9 Report confirmed deposit |
| 9 Report confirmed deposit | `DepositNotification` [Kafka] | 10 Record deposit |
| 10 Record deposit | `PostingRequestedEvent` [Kafka] | 11 Postings |
| 11 Postings | `PostingProcessedEvent` [Kafka] | 10 Record deposit |
| 10 Record deposit | `DepositScreeningRequest` [Kafka] | 12 Screen the deposit |
| 12 Screen the deposit | `DepositScreeningDecision` [Kafka] | 13 Screening proceeds? |
| 13 Screening proceeds? | Proceed: fresh venue terms | 14 Fresh Estimate within 2%? |
| 14 Fresh Estimate within 2%? | Yes: `RequestTransferCommand` `SWEEP_TO_VENUE` [Kafka] | 15 Sweep to the Venue funding address |
| 15 Sweep | `TransferSettledEvent` [Kafka] | 16 Request sweep, Venue Orders, payout |
| 16 Request sweep, Venue Orders, payout | Watch, Venue Order, Withdraw commands [Kafka] | 17 Watch credit, fill, withdraw |
| 17 Watch credit, fill, withdraw | Settled events [Kafka] | 16 Request sweep, Venue Orders, payout |
| 16 Request sweep, Venue Orders, payout | Sweep, fill and payout Postings [Kafka] | 11 Postings |
| 17 Watch credit, fill, withdraw | Coins to the Recipient Address | 18 Receive coins |
| 16 Request sweep, Venue Orders, payout | Status Finished | 7 Status Page |

**Narrative.** The Guest's Estimate comes from venue-service's terms through exchange-service's Guest API. Creating the Exchange reserves a Deposit Address in custody-service and starts the Exchange Workflow through the outbox. The Guest sends coins. custody-service reports the confirmed deposit on Kafka, and the Workflow has it posted in the Ledger and screened by compliance-service. On proceed, a fresh Estimate within 2% of the first lets the Workflow sweep the deposit to the Venue. It then asks venue-service to watch for the credit, fill Venue Orders and withdraw the proceeds to the Recipient Address, posting each step. The Guest follows the Status on the website and receives the coins. The detours (hold, drift, refuse, stop) are use cases UC-17, UC-06, UC-10 and UC-18. The card without a number is reference data the Estimator reads. exchange-service's Guest API, Exchange Workflow and outbox are folded into one lane, as are venue-service's executors, to keep the view at seven lanes.

## Use-case catalogue

| ID | Use case | Primary actor | Specs | Diagram |
|---|---|---|---|---|
| UC-01 | Get an Estimate | Guest | guest-estimate, venue-quote, exchange-form, website | [uc-01](UC-01-Get-An-Estimate) |
| UC-02 | Create an Exchange | Guest | exchange-creation, exchange-creation-website, exchange-form, address-validation, creation-limits, creation-pause, deposit-address-pool, action-tokens, compliance-screening, exchange-workflow | [uc-02](UC-02-Create-An-Exchange) |
| UC-03 | Follow an Exchange | Guest | exchange-status-page, exchange-tracker, action-tokens, website | [uc-03](UC-03-Follow-An-Exchange) |
| UC-04 | Receive a deposit | custody vendor (BitGo) | deposit-notification, transfer-webhook-registration, custody-service, exchange-deposit, deposit-drop | [uc-04](UC-04-Receive-A-Deposit) |
| UC-05 | Screen a deposit | Exchange Workflow | exchange-deposit-screening, deposit-screening, compliance-screening | [uc-05](UC-05-Screen-A-Deposit) |
| UC-06 | Re-check and approve | Guest | exchange-approval, action-tokens, exchange-status-page, exchange-refund, guest-estimate, venue-quote | [uc-06](UC-06-Recheck-And-Approve) |
| UC-07 | Sweep to the Venue | Exchange Workflow | exchange-sweep, custody-transfers, venue-funding-address, venue-deposit-credit | [uc-07](UC-07-Sweep-To-The-Venue) |
| UC-08 | Convert on the Venue | Exchange Workflow | exchange-conversion, venue-orders | [uc-08](UC-08-Convert-On-The-Venue) |
| UC-09 | Pay out | Exchange Workflow | exchange-payout, venue-withdrawals | [uc-09](UC-09-Pay-Out) |
| UC-10 | Refund a deposit | Guest | exchange-refund, refund-screening, unclaimed-funds, exchange-operator-recovery, custody-transfers, venue-withdrawals, compliance-screening | [uc-10](UC-10-Refund-A-Deposit) |
| UC-11 | Expire and release the Deposit Address | Exchange Workflow | exchange-workflow, exchange-deposit, deposit-address-cooldown, deposit-address-pool, exchange-status-notifications | [uc-11](UC-11-Expire-And-Release-The-Deposit-Address) |
| UC-12 | Notify the Guest | Notifier | exchange-status-notifications, exchange-notices, action-tokens, action-link-reissue | [uc-12](UC-12-Notify-The-Guest) |
| UC-13 | Handle an extra deposit | Extra Deposit Workflow | extra-deposits, custody-transfers, deposit-address-cooldown, write-offs, operator-audit-trail | [uc-13](UC-13-Handle-An-Extra-Deposit) |
| UC-14 | Refund a cooldown deposit | Extra Deposit Workflow | extra-deposits, refund-screening, cooldown-deposit-review, cooldown-deposit-refund-pending, unclaimed-funds, compliance-review, deposit-screening | [uc-14](UC-14-Refund-A-Cooldown-Deposit) |
| UC-15 | Return an unassigned deposit | Operator | unassigned-deposits, deposit-notification, custody-transfers, operator-audit-trail, write-offs | [uc-15](UC-15-Return-An-Unassigned-Deposit) |
| UC-16 | Operator views an Exchange | Operator | ops-console-access, ops-console-exchanges, operator-audit-trail, ledger-service, compliance-review | [uc-16](UC-16-Operator-Views-An-Exchange) |
| UC-17 | Review a held Exchange | Operator | exchange-review, compliance-review, exchange-deposit-screening, operator-audit-trail, exchange-refund | [uc-17](UC-17-Review-A-Held-Exchange) |
| UC-18 | Recover a stopped Exchange | Operator | exchange-operator-recovery, exchange-workflow, exchange-payout, venue-withdrawals, refund-screening, operator-audit-trail | [uc-18](UC-18-Recover-A-Stopped-Exchange) |
| UC-19 | Approve a write-off | Operator | write-offs, ledger-postings, operator-audit-trail, exchange-operator-recovery, deposit-drop | [uc-19](UC-19-Approve-A-Write-Off) |
| UC-20 | Pause Exchange creation | Operator | creation-pause, exchange-creation, exchange-creation-website, operator-audit-trail, ops-console-access | [uc-20](UC-20-Pause-Exchange-Creation) |
| UC-21 | Post to the Ledger | Workflow Activities (any poster) | ledger-postings, ledger-service | [uc-21](UC-21-Post-To-The-Ledger) |

Each row's Specs column lists the same specs as the Specs line of its sequence file.

### Capability coverage

Every one of the 55 capabilities in [openspec/specs](https://github.com/Puneethkumarck/crypto-swap/tree/main/openspec/specs) is checked against the Specs column above.

| Result | Capabilities |
|---|---|
| Covered (51) | action-link-reissue, action-tokens, address-validation, compliance-review, compliance-screening, cooldown-deposit-refund-pending, cooldown-deposit-review, creation-limits, creation-pause, custody-service, custody-transfers, deposit-address-cooldown, deposit-address-pool, deposit-drop, deposit-notification, deposit-screening, exchange-approval, exchange-conversion, exchange-creation, exchange-creation-website, exchange-deposit, exchange-deposit-screening, exchange-form, exchange-notices, exchange-operator-recovery, exchange-payout, exchange-refund, exchange-review, exchange-status-notifications, exchange-status-page, exchange-sweep, exchange-tracker, exchange-workflow, extra-deposits, guest-estimate, ledger-postings, ledger-service, operator-audit-trail, ops-console-access, ops-console-exchanges, refund-screening, transfer-webhook-registration, unassigned-deposits, unclaimed-funds, venue-deposit-credit, venue-funding-address, venue-orders, venue-quote, venue-withdrawals, website, write-offs |
| Not covered (4) | agent-guardrails, architecture-rules, build-harness, information-pages |

The first three describe how the code is built and checked, not how the running system behaves; they belong to the development view. information-pages is static content with no runtime flow. See Open questions.

## Trace

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Lane Guest | Swimlane | Guest | Functional [domain](Functional-Domain), [L2](Context-L2-Containers) | traced |
| Lane website | Swimlane | website (W1 Exchange Form, W2 Status Page) | [Component map](Context-Component-Map) | traced |
| Lane exchange-service | Swimlane | E1, E5, E8, E10, E11, E12 | Component map | traced |
| Lane custody-service | Swimlane | C1, C3, C4, C5 | Component map | traced |
| Lane compliance-service | Swimlane | O1, O2 | Component map | traced |
| Lane venue-service | Swimlane | V1, V2, V3, V4 | Component map | traced |
| Lane ledger-service | Swimlane | L1, L2 | Component map | traced |
| Card 8 Send coins to the Deposit Address | Swimlane | A1 "Send coins from own wallet" | Functional [P3 part A](Functional-Execute-An-Exchange) | traced |
| Card 9 Report confirmed deposit | Swimlane | S1 "Learn of the transfer and match it" | Functional P3 part A | traced |
| Card 10 Record deposit, request Posting | Swimlane | S2, S3 | Functional P3 part A | traced |
| Cards 12 Screen the deposit and 13 Screening proceeds? | Swimlane | S4 "Screen the deposit", D2 decision | Functional P3 part A | traced |
| Card 14 Fresh Estimate within 2%? | Swimlane | S5, constraint C2 | Functional P3 part A | traced |
| Cards 15 Sweep and 17 credit, fills, withdraw | Swimlane | S1 to S5 | Functional [P3 part B](Functional-Execute-An-Exchange) | traced |
| Card 11 Postings | Swimlane | Posting tables of ledger-service | [Information: ledger-service](Information-Ledger-Service) | traced |
| Data card: exchange_service store | Swimlane | Exchange, Stage history and outbox tables | [Information: exchange-service](Information-Exchange-Service) | traced |
| Hand-over "Exchange ID [HTTP /internal]" | Swimlane | `PUT /internal/v1/exchanges/{exchangeId}/deposit-address` | Component map, synchronous routes | traced |
| Hand-over "Venue terms [HTTP /internal]" | Swimlane | `GET` quotes, venue-service | Component map, synchronous routes | traced |
| Hand-overs and steps `[Kafka]` | Swimlane, sequences | Topics table | Component map, Kafka topics | traced |
| Refund Address screening at acceptance, return destination screening | UC-10, UC-13, UC-15 | `POST /internal/v1/screenings/recipient-address` | Component map, synchronous routes ("at creation" only) | contradiction |
| Sell-back topic | UC-10 diagram 10.3 | `venue-place-order-commands` (code) | exchange-operator-recovery spec says `venue-order-commands` | contradiction |
| Ops action reaches the Workflow | UC-17, UC-18 | Signals through the outbox (no update methods in code) | ADR-0005 says "signals or updates" | contradiction |
| `ReleaseDepositAddressConsumer` | UC-11 | C3 Deposit Address Pool | Component map lists only `domain/depositaddress` | gap |
| Result Consumers applying results with no Workflow | UC-15, UC-19, UC-13 (closed records) | E11 Result Consumers | Component map says "Turn result events into Workflow signals" | gap |
| Functional P3 to P7 | Functional view | UC-01 to UC-21 | This catalogue, Overview lanes | traced |

## Open questions

1. **Uncovered capabilities.** agent-guardrails, architecture-rules and build-harness have no runtime use case. Confirm they belong to the development view. information-pages has no flow; should it join UC-01 or UC-03 as a page the Guest reads?
2. **Recipient-address route reused.** `POST /internal/v1/screenings/recipient-address` also screens Refund Addresses (Guest, operator, release from hold) and extra and unassigned deposit return destinations, under `REFUND_ADDRESS:` and `RETURN_DESTINATION:` references. The component map's purpose column and the L2 flow label say only "at creation". Which should change?
3. **Sell-back topic name.** The exchange-operator-recovery spec names `venue-order-commands`; code and the component map use `venue-place-order-commands`. The spec looks stale.
4. **ADR-0005 "signals or updates".** The code uses only signals, relayed by the outbox. Should ADR-0005 be refined, as ADR-0024 refined it for results?
5. **Result Consumers' responsibility.** E11 also applies results directly for unassigned deposits, Write-offs and closed extra-deposit records, and the deposit consumer opens extra-deposit records. Should the component map widen E11's responsibility or split it?
6. **Holding move for the Exchange's own deposit.** This view places it under UC-10 (diagram 10.2) and the Cooldown deposit's under UC-14. The functional view puts unclaimed deposits in P4. Is that split right for readers?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
