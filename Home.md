# crypto-swap architecture description

A snapshot of the current (v1) architecture of crypto-swap, as one model seen through seven viewpoints, plus quality perspective reviews. It follows the method of *Modeling Software Architecture*: C4 levels 1-3 for structure, a sequence diagram per use case, and the information, operational, concurrency, development and deployment views.

- **State:** `current`, read from the code on `main` at commit `695c0d17`. The production deployment view is `target`: decided by ADRs, not built.
- **Date:** 2026-12-14.
- **System boundary:** the five backend services, the website, and the Kafka, Temporal and MySQL they run on. BitGo, Binance, Didit, Postmark and the blockchain networks are external systems.
- **Decisions** live in [`docs/adr`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/adr). This model links to them and does not restate them. Where a view and an ADR disagree, the ADR wins, and the view records the difference as an open question.
- **Language** follows [CONTEXT.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/CONTEXT.md).
- **Diagrams** are SVGs with icons, built from specs by [diagrams/build.py](Diagrams); edit the spec and rebuild, never the SVG. They draw no arrows: layers, lanes and step numbers carry order and dependency. Every diagram has a legend and a detail table directly under it. Element types are in [metamodel.md](Metamodel).

## Map of views

| # | Viewpoint | Question | Reader | Start here | State |
|---|---|---|---|---|---|
| - | Metamodel | Which element types, and how are they styled? | Everyone | [metamodel.md](Metamodel) | current |
| 1 | Functional | What must the system do? | Product, business | [functional/](Functional) | current |
| 2 | Context (C4) | What is the logical structure? | Management (L1), leads (L2), developers (L3) | [context/](Context) | current |
| 3 | Information | What data does it hold, and how is it shaped? | Developers, auditors | [information/](Information) | current |
| 4 | Operational | How do functions, components and data work together, per use case? | Developers, operators | [operational/](Operational) | current |
| 5 | Concurrency | Where does work overlap, and what keeps it correct? | Senior developers | [concurrency/](Concurrency) | current |
| 6 | Development | Where does code live, and how does a change ship? | Contributors, human or agent | [development/](Development) | current |
| 7 | Deployment | Where does each component run? | Operations | [deployment/](Deployment) | current (local, CI); target (production) |
| - | Perspectives | Does the architecture meet its quality concerns? | Leads, reviewers | [perspectives/](Perspectives) | current |

## C4 diagrams

| Level | Diagram |
|---|---|
| 1 System context | [context/l1-system-context.md](Context-L1-System-Context) |
| 2 Containers | [context/l2-containers.md](Context-L2-Containers) |
| 3 Components | [website](Context-L3-Website), [exchange-service](Context-L3-Exchange-Service), [custody-service](Context-L3-Custody-Service), [venue-service](Context-L3-Venue-Service), [ledger-service](Context-L3-Ledger-Service), [compliance-service](Context-L3-Compliance-Service) |
| Catalogue | [context/component-map.md](Context-Component-Map): every component, Kafka topic and internal route, with its canonical name |

## Use cases and sequence diagrams

One file per use case, each with a sequence diagram of the main path, branches for timeouts and refusals, alternate flows and the source files it was read from. [operational/README.md](Operational) maps every one of the 55 OpenSpec capabilities to a use case.

| ID | Use case | Primary actor |
|---|---|---|
| [UC-01](UC-01-Get-An-Estimate) | Get an Estimate | Guest |
| [UC-02](UC-02-Create-An-Exchange) | Create an Exchange | Guest |
| [UC-03](UC-03-Follow-An-Exchange) | Follow an Exchange | Guest |
| [UC-04](UC-04-Receive-A-Deposit) | Receive a deposit | BitGo (for the Guest) |
| [UC-05](UC-05-Screen-A-Deposit) | Screen a deposit | Exchange Workflow |
| [UC-06](UC-06-Recheck-And-Approve) | Re-check the Estimate and approve | Exchange Workflow, Guest |
| [UC-07](UC-07-Sweep-To-The-Venue) | Sweep to the Venue | Exchange Workflow |
| [UC-08](UC-08-Convert-On-The-Venue) | Convert on the Venue | Exchange Workflow |
| [UC-09](UC-09-Pay-Out) | Pay out | Exchange Workflow |
| [UC-10](UC-10-Refund-A-Deposit) | Refund a deposit | Exchange Workflow, Guest |
| [UC-11](UC-11-Expire-And-Release-The-Deposit-Address) | Expire and release the Deposit Address | Exchange Workflow (timers) |
| [UC-12](UC-12-Notify-The-Guest) | Notify the Guest | Notifier, Operator |
| [UC-13](UC-13-Handle-An-Extra-Deposit) | Handle an Extra deposit | Extra Deposit Workflow, Operator |
| [UC-14](UC-14-Refund-A-Cooldown-Deposit) | Refund a Cooldown deposit | Extra Deposit Workflow, Guest, Operator |
| [UC-15](UC-15-Return-An-Unassigned-Deposit) | Return an Unassigned deposit | Operator |
| [UC-16](UC-16-Operator-Views-An-Exchange) | Operator views an Exchange | Operator |
| [UC-17](UC-17-Review-A-Held-Exchange) | Review a held Exchange | Operator |
| [UC-18](UC-18-Recover-A-Stopped-Exchange) | Recover a stopped Exchange | Operator |
| [UC-19](UC-19-Approve-A-Write-Off) | Approve a Write-off | Operator |
| [UC-20](UC-20-Pause-Exchange-Creation) | Pause Exchange creation | Operator |
| [UC-21](UC-21-Post-To-The-Ledger) | Post to the Ledger (shared by every money movement) | Workflow Activities |

## Other views worth knowing

- [information/stage-status.md](Information-Stage-Status): all 73 Stages grouped by the Status each maps to.
- [information/events.md](Information-Events): every Kafka event, its key, topic, producer and consumer, and the idempotency reference formats.
- [concurrency/README.md](Concurrency): seven pipelines and the main concurrency risks.
- [development/l3-quality-gates.md](Development-L3-Quality-Gates): what `make fast` and `make check` run, and what each step catches.
- [deployment/l3-local.md](Deployment-L3-Local): the laptop environment against vendor test environments.

## Model-wide open questions

Found while modeling, where specs, ADRs and code disagree. Each view has its own list of open questions too.

1. **Workflow at a stop.** exchange-conversion, exchange-payout and exchange-sweep say the Workflow "SHALL complete" at a stop. exchange-operator-recovery says it "SHALL NOT end", and `ExchangeWorkflowImpl` waits for an operator. The sequences draw what the code does.
2. **Signals, not updates.** ADR-0005 says Ops Console actions reach the Workflow "as signals or updates". The code uses only signals, relayed by the outbox.
3. **Sell-back topic name.** The exchange-operator-recovery spec says `venue-order-commands`; the code uses `venue-place-order-commands`.
4. **Ingress routes.** ADR-0017 has the ingress forward only `/v1/guest/**` and `/webhooks/{vendor}/**`. The local proxy forwards `/v1/`, and BitGo reaches custody-service through a tunnel. No production ingress exists yet.
5. **Asset names.** custody-service uses `USDT_ERC20` and `USDC_ERC20`; the other services use `USDT` and `USDC`.
6. **Unused internal routes.** `GET /internal/v1/deposit-address-pools/{asset}` and `GET /internal/v1/balances` have no caller in v1.
7. **Production.** Hosting provider, ingress, private network, secrets, and Temporal Cloud credentials are undecided. See [deployment/README.md](Deployment).
8. **Supported networks.** v1 supports only Bitcoin and Ethereum (the `Network` enums), but CONTEXT.md defines an Asset with the example "USDT on Tron".

## Keeping it current

The model is a snapshot. Take a new one when a change moves a box, a flow, a table or a topic. Update the component map first, because every other view takes its names from it. Then update the affected views and this index's date and commit.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
