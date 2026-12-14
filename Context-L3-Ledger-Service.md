# Level 3: ledger-service components

**Reader:** developers changing ledger-service. **Question:** which component of ledger-service does what, and how do Postings come in and go out?

ledger-service has no vendor. It is the audit boundary for money: our double-entry record of where every coin is and whose it is ([ADR-0008](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0008-monorepo-of-five-hexagonal-services.md), [ADR-0013](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0013-crypto-amounts-beside-fiat-money.md)). Losses reach `LOSSES` only through a Write-off an operator approved ([ADR-0031](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0031-losses-are-written-off-after-an-operator-approves.md)). Paths below are relative to `ledger-service/ledger-service/src/main/java/com/cryptoswap/ledger/`.

![ledger-service components in five hexagonal layers: callers (exchange-service, the ledger-posting-requests topic), inbound adapters (Internal Ledger API, Posting Consumer), domain (Ledger), outbound adapter (Ledger Outbox), dependencies (the ledger_service database, the ledger-posting-results topic)](img/ctx_l3_ledger_service.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Box in the middle layers | A component of ledger-service; the type line starts with its ID (L1–L4) from [component-map.md](Context-Component-Map) |
| Kafka at the top and at the bottom | The topics the service reads sit with the callers; the topics it writes, which exchange-service reads, sit with the dependencies |
| Database box | The service's own database: only this service touches it |
| `HTTP /internal` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `Kafka` | Asynchronous event; ledger-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)). Topic names take the optional `RESOURCE_NAME_PREFIX`; the consumed topic has a `-dlq` dead-letter topic. |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | exchange-service → `ledger-posting-requests` | `PostingRequestedEvent` | Kafka |
| 2 | `ledger-posting-requests` → L1 Posting Consumer | `PostingRequestedEvent` | Kafka |
| 3 | L1 → L2 Ledger | Posting request with its reference | in process |
| 4 | L2 → L4 Ledger Outbox | Posting recorded or refused | in process |
| 5 | L4 → `ledger-posting-results` | `PostingProcessedEvent` | Kafka |
| 6 | `ledger-posting-results` → exchange-service | Posting results | Kafka |
| 7 | L2 → L3 Internal Ledger API | Postings, balances | in process |
| 8 | L3 → exchange-service | Postings of an Exchange. exchange-service asks; the data moves from L3 | HTTP `/internal` |
| 9 | L2 — ledger_service | Postings, refusals, balances | MySQL |

## Narrative

Follow **one Posting**. The Exchange Workflow in exchange-service writes a `PostingRequestedEvent` to its outbox, for example the deposit owed to the Guest, with a reference built from the Exchange ID and its Stage. It arrives on `ledger-posting-requests`. The Posting Consumer (L1) hands it to the Ledger (L2), which records a balanced double-entry Posting once per reference; a request that would not balance, or reuses a reference for something else, is refused and the refusal is kept. The Ledger Outbox (L4) publishes a `PostingProcessedEvent`, recorded or refused, on `ledger-posting-results`, and exchange-service signals the waiting Workflow. An operator reading an Exchange in the Ops Console gets its Postings from the Internal Ledger API (L3) at `GET /internal/v1/exchanges/{exchangeId}/postings`. L3 also serves `GET /internal/v1/balances`, which no other service calls in v1.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| L1 Posting Consumer | Component | observed | `application/stream/posting/PostingRequestedConsumer.java` |
| L2 Ledger | Component | observed | `domain/posting` |
| L3 Internal Ledger API | Component | observed | `application/controller/posting/InternalPostingController.java`, `application/controller/balance/InternalBalanceController.java` |
| L4 Ledger Outbox | Component | observed | `infrastructure/stream` |
| `GET /internal/v1/balances` | Route | observed, no caller | Served by L3; `ledger-service-client` has `findBalances`, but no main code in exchange-service calls it |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
