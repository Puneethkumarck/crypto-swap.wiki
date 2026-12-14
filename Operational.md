# Operational view

**Question:** how does crypto-swap carry out each functional process in practice? Which component does each step, which data passes between them, and over which transport?

**Audience:** engineers and operators who change, run or support the system, and reviewers who check that the functional, context and information views agree. Product readers can follow the overview and the swimlane; the sequence diagrams are for engineers.

**State:** current, read from the code and specs on 2026-12-14. Every lane and participant uses a name from the [component map](Context-Component-Map), and every topic its real name. Processes come from the [functional view](Functional).

**Notation.** The overview and the swimlane are Mermaid flowcharts in the swimlane style of the [metamodel](Metamodel). Each use case is a Mermaid sequence diagram under [sequences/](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture/operational/sequences), with a legend under each diagram. Message transports are `[HTTP]` (public or ops route), `[HTTP /internal]` (private-network route, ADR-0017), `[HTTPS]` (vendor API), `[Kafka topic]` (through the sender's outbox, ADR-0014) and `[Temporal]` (Workflow start, signal or Activity, ADR-0024).

## Overview: use cases linked by the data they hand each other

```mermaid
flowchart LR
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef manual fill:#fde68a,stroke:#92400e
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4

  W["Guest wallet and blockchain networks<br/>[External]"]:::external

  subgraph P12["P1 and P2: Estimate and create"]
    U01["UC-01 Get an Estimate"]:::auto
    U02["UC-02 Create an Exchange"]:::auto
    U20["UC-20 Pause Exchange creation"]:::manual
  end
  subgraph P3["P3 Execute an Exchange"]
    U04["UC-04 Receive a deposit"]:::auto
    U05["UC-05 Screen a deposit"]:::auto
    U06["UC-06 Re-check and approve"]:::auto
    U07["UC-07 Sweep to the Venue"]:::auto
    U08["UC-08 Convert on the Venue"]:::auto
    U09["UC-09 Pay out"]:::auto
    U11["UC-11 Expire and release the Deposit Address"]:::auto
  end
  subgraph P45["P4 and P5: refunds and irregular deposits"]
    U10["UC-10 Refund a deposit"]:::auto
    U13["UC-13 Handle an extra deposit"]:::auto
    U14["UC-14 Refund a cooldown deposit"]:::auto
    U15["UC-15 Return an unassigned deposit"]:::manual
  end
  subgraph P6["P6 Notify and follow"]
    U03["UC-03 Follow an Exchange"]:::auto
    U12["UC-12 Notify the Guest"]:::auto
  end
  subgraph P7["P7 Operate"]
    U16["UC-16 Operator views an Exchange"]:::manual
    U17["UC-17 Review a held Exchange"]:::manual
    U18["UC-18 Recover a stopped Exchange"]:::manual
    U19["UC-19 Approve a write-off"]:::manual
  end
  U21["UC-21 Post to the Ledger"]:::auto

  U01 -- "Estimate" --> U02
  U20 -- "Paused scope" --> U02
  U02 -- "Exchange ID, Deposit Address, deadline" --> U04
  W -- "Deposit transfer" --> U04
  U04 -- "Confirmed, posted deposit" --> U05
  U05 -- "Proceed decision" --> U06
  U05 -- "Hold decision" --> U17
  U17 -- "Release or refund decision" --> U06
  U06 -- "Amount cleared for the sweep" --> U07
  U07 -- "Venue credit" --> U08
  U08 -- "Proceeds less Venue fees" --> U09
  U09 -- "Payout coins" --> W
  U06 -- "Refund reason" --> U10
  U10 -- "Refund coins" --> W
  U02 -- "Deposit deadline" --> U11
  U09 -- "Payout posted, cooldown start" --> U11
  U10 -- "Refund posted, cooldown start" --> U11
  U04 -- "Transfer the Exchange did not take" --> U13
  U13 -- "Cooldown record" --> U14
  U04 -- "Deposit with no Exchange ID" --> U15
  U07 -- "Stopped step" --> U18
  U18 -- "Retry, return or refund order" --> U10
  U10 -- "Shortfall or drop loss" --> U19
  U13 -- "Drop after return" --> U19
  U15 -- "Drop after return" --> U19
  U04 -- "Status change" --> U12
  U12 -- "Action token" --> U03
  U21 -- "Posting results" --> U16
```

| Shape / style | Meaning |
|---|---|
| Blue rectangle | Use case the system drives |
| Amber rectangle | Use case an Operator drives |
| Grey, dashed border | Outside crypto-swap |
| Subgraph | The functional process (P1 to P7) the use case implements |
| Arrow | Data one use case hands to the next |

UC-21 serves every use case that posts: the Exchange Workflow, the Extra Deposit Workflow, Unassigned Deposits and Write-offs all publish to `ledger-posting-requests` and read `ledger-posting-results`. Only one of those arrows is drawn. Likewise every Status change, not only UC-04's, reaches UC-12 and UC-03.

## Swimlane: Execute an Exchange, main route

The route where the deposit is screened clear, the fresh Estimate is within 2%, and conversion and payout succeed.

```mermaid
flowchart LR
  subgraph LG["Guest [Persona]"]
    s([Start]) --> g1["Pick pair and amount"]
    g2["Give Recipient Address, optional Refund Address and email"]
    g3["Send coins to the Deposit Address"]
    g4(["Receive coins: Finished"])
  end
  subgraph LW["website [Container: Next.js]"]
    w1["Exchange Form: Estimate, review, create with action secret"]
    w2["Status Page: Deposit Address, Status"]
  end
  subgraph LX["exchange-service [Container: Spring Boot]"]
    x0["Build Estimate"]
    x1["Create Exchange, start Exchange Workflow"]
    x2["Record deposit, request Posting, then screening"]
    x3{"Screening proceeds?"}
    x4{"Fresh Estimate within 2%?"}
    x5["Request sweep, Venue Orders, payout"]
    xs[("exchange_service: Exchange, Stage, outbox")]
  end
  subgraph LV["venue-service [Container: Spring Boot]"]
    v1["Quote venue terms"]
    v2["Watch credit, fill Venue Orders, withdraw"]
  end
  subgraph LC["custody-service [Container: Spring Boot]"]
    c1["Reserve Deposit Address"]
    c2["Report confirmed deposit"]
    c3["Sweep to the Venue funding address"]
  end
  subgraph LL["ledger-service [Container: Spring Boot]"]
    l1[("Postings: deposit, sweep, fills, payout")]
  end
  subgraph LO["compliance-service [Container: Spring Boot]"]
    o1["Screen the deposit"]
  end

  g1 -- "Pair, amount" --> w1
  w1 -- "Estimate request [HTTP /v1/guest]" --> x0
  v1 -.->|"Venue terms [HTTP /internal]"| x0
  x0 -- "Estimate" --> g2
  g2 -- "Addresses, email" --> w1
  w1 -- "Create request, action secret [HTTP /v1/guest]" --> x1
  x1 -- "Exchange ID [HTTP /internal]" --> c1
  x1 --> xs
  c1 -- "Deposit Address" --> w2
  w2 --> g3
  g3 -- "Transfer, reported by BitGo" --> c2
  c2 -- "DepositNotification [Kafka]" --> x2
  x2 -- "PostingRequestedEvent [Kafka]" --> l1
  l1 -- "PostingProcessedEvent [Kafka]" --> x2
  x2 -- "DepositScreeningRequest [Kafka]" --> o1
  o1 -- "DepositScreeningDecision [Kafka]" --> x3
  x3 -- "Proceed: fresh venue terms" --> x4
  x4 -- "Yes: RequestTransferCommand SWEEP_TO_VENUE [Kafka]" --> c3
  c3 -- "TransferSettledEvent [Kafka]" --> x5
  x5 -- "Watch, Venue Order, Withdraw commands [Kafka]" --> v2
  v2 -- "Settled events [Kafka]" --> x5
  x5 -- "Sweep, fill and payout Postings [Kafka]" --> l1
  v2 -- "Coins to the Recipient Address" --> g4
  x5 -- "Status Finished" --> w2
```

| Shape / style | Meaning |
|---|---|
| Subgraph | A lane: one persona or one container |
| Rectangle | Activity |
| Diamond | Decision; only the main-route answer is drawn |
| Cylinder | Data at rest in the lane's own database |
| Stadium | Start and finish |
| Arrow label | The data passed and its transport |
| Dotted arrow | Reference data read by the step |

**Narrative.** The Guest's Estimate comes from venue-service's terms through exchange-service's Guest API. Creating the Exchange reserves a Deposit Address in custody-service and starts the Exchange Workflow through the outbox. The Guest sends coins. custody-service reports the confirmed deposit on Kafka, and the Workflow has it posted in the Ledger and screened by compliance-service. On proceed, a fresh Estimate within 2% of the first lets the Workflow sweep the deposit to the Venue. It then asks venue-service to watch for the credit, fill Venue Orders and withdraw the proceeds to the Recipient Address, posting each step. The Guest follows the Status on the website and receives the coins. The detours (hold, drift, refuse, stop) are use cases UC-17, UC-06, UC-10 and UC-18. The dotted arrow is reference data the Estimator reads. exchange-service's Guest API, Exchange Workflow and outbox are folded into one lane, as are venue-service's executors, to keep the view at seven lanes.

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
| g3 Send coins to the Deposit Address | Swimlane | A1 "Send coins from own wallet" | Functional [P3 part A](Functional-Execute-An-Exchange) | traced |
| c2 Report confirmed deposit | Swimlane | S1 "Learn of the transfer and match it" | Functional P3 part A | traced |
| x2 Record deposit, request Posting | Swimlane | S2, S3 | Functional P3 part A | traced |
| x3 Screening proceeds? and o1 | Swimlane | S4 "Screen the deposit", D2 decision | Functional P3 part A | traced |
| x4 Fresh Estimate within 2%? | Swimlane | S5, constraint C2 | Functional P3 part A | traced |
| c3 Sweep, v2 credit, fills, withdraw | Swimlane | S1 to S5 | Functional [P3 part B](Functional-Execute-An-Exchange) | traced |
| l1 Postings | Swimlane | Posting tables of ledger-service | [Information: ledger-service](Information-Ledger-Service) | traced |
| xs exchange_service store | Swimlane | Exchange, Stage history and outbox tables | [Information: exchange-service](Information-Exchange-Service) | traced |
| Arrow "Exchange ID [HTTP /internal]" | Swimlane | `PUT /internal/v1/exchanges/{exchangeId}/deposit-address` | Component map, synchronous routes | traced |
| Arrow "Venue terms [HTTP /internal]" | Swimlane | `GET` quotes, venue-service | Component map, synchronous routes | traced |
| Arrows `[Kafka]` | Swimlane, sequences | Topics table | Component map, Kafka topics | traced |
| Refund Address screening at acceptance, return destination screening | UC-10, UC-13, UC-15 | `POST /internal/v1/screenings/recipient-address` | Component map, synchronous routes ("at creation" only) | contradiction |
| Sell-back topic | UC-10 diagram 10.3 | `venue-place-order-commands` (code) | exchange-operator-recovery spec says `venue-order-commands` | contradiction |
| Ops action reaches the Workflow | UC-17, UC-18 | Signals through the outbox (no update methods in code) | ADR-0005 says "signals or updates" | contradiction |
| `ReleaseDepositAddressConsumer` | UC-11 | C3 Deposit Address Pool | Component map lists only `domain/depositaddress` | gap |
| Result Consumers applying results with no Workflow | UC-15, UC-19, UC-13 (closed records) | E11 Result Consumers | Component map says "Turn result events into Workflow signals" | gap |
| Functional P3 to P7 | Functional view | UC-01 to UC-21 | This catalogue, Overview subgraphs | traced |

## Open questions

1. **Uncovered capabilities.** agent-guardrails, architecture-rules and build-harness have no runtime use case. Confirm they belong to the development view. information-pages has no flow; should it join UC-01 or UC-03 as a page the Guest reads?
2. **Recipient-address route reused.** `POST /internal/v1/screenings/recipient-address` also screens Refund Addresses (Guest, operator, release from hold) and extra and unassigned deposit return destinations, under `REFUND_ADDRESS:` and `RETURN_DESTINATION:` references. The component map's purpose column and the L2 flow label say only "at creation". Which should change?
3. **Sell-back topic name.** The exchange-operator-recovery spec names `venue-order-commands`; code and the component map use `venue-place-order-commands`. The spec looks stale.
4. **ADR-0005 "signals or updates".** The code uses only signals, relayed by the outbox. Should ADR-0005 be refined, as ADR-0024 refined it for results?
5. **Result Consumers' responsibility.** E11 also applies results directly for unassigned deposits, Write-offs and closed extra-deposit records, and the deposit consumer opens extra-deposit records. Should the component map widen E11's responsibility or split it?
6. **Holding move for the Exchange's own deposit.** This view places it under UC-10 (diagram 10.2) and the Cooldown deposit's under UC-14. The functional view puts unclaimed deposits in P4. Is that split right for readers?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
