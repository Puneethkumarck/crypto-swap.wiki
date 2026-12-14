# Level 3: ledger-service components

**Reader:** developers changing ledger-service. **Question:** which component of ledger-service does what, and how do Postings come in and go out?

ledger-service has no vendor. It is the audit boundary for money: our double-entry record of where every coin is and whose it is ([ADR-0008](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0008-monorepo-of-five-hexagonal-services.md), [ADR-0013](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0013-crypto-amounts-beside-fiat-money.md)). Losses reach `LOSSES` only through a Write-off an operator approved ([ADR-0031](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0031-losses-are-written-off-after-an-operator-approves.md)). Paths below are relative to `ledger-service/ledger-service/src/main/java/com/cryptoswap/ledger/`.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  EX["exchange-service<br/>[Container: Spring Boot]<br/>Exchange Workflow, Ops Console API"]:::container
  KIN[("ledger-posting-requests<br/>[Topic: Kafka]<br/>PostingRequestedEvent")]:::store
  KOUT[("ledger-posting-results<br/>[Topic: Kafka]<br/>PostingProcessedEvent")]:::store

  subgraph LES["ledger-service [Container: Spring Boot]"]
    L1["Posting Consumer<br/>[Component: Kafka consumer]<br/>Applies posting requests once per reference"]:::component
    L2["Ledger<br/>[Component: domain]<br/>Balanced double-entry Postings and account balances"]:::component
    L3["Internal Ledger API<br/>[Component: REST controller]<br/>Read an Exchange's Postings and balances"]:::component
    L4["Ledger Outbox<br/>[Component: transactional outbox]<br/>Publishes posting results"]:::component
  end

  DBL[("ledger_service<br/>[Store: MySQL]<br/>Postings, refusals, balances")]:::store

  EX -- "PostingRequestedEvent [Kafka]" --> KIN
  KIN -- "PostingRequestedEvent [Kafka]" --> L1
  L1 -- "Posting request with its reference" --> L2
  L2 -- "Posting recorded or refused" --> L4
  L4 -- "PostingProcessedEvent [Kafka]" --> KOUT
  KOUT -- "Posting results [Kafka]" --> EX
  L2 -- "Postings, balances" --> L3
  L3 -- "Postings of an Exchange [HTTP /internal]" --> EX
  L2 --- DBL
```

| Shape / style | Meaning |
|---|---|
| Rectangle, teal | Component of ledger-service |
| Rectangle, blue | Neighbouring container we build |
| Cylinder, green | Kafka topic, or the service's own database (undirected line: only this service touches it) |
| Box titled `ledger-service [Container]` | The container; nesting means *contains* |
| Solid arrow | Data flow, pointing the way the data moves; a read is drawn from the element that answers |
| `[HTTP /internal]` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `[Kafka]` | Asynchronous event; ledger-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)). Topic names take the optional `RESOURCE_NAME_PREFIX`; the consumed topic has a `-dlq` dead-letter topic. |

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
