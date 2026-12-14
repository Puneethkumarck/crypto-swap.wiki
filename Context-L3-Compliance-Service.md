# Level 3: compliance-service components

**Reader:** developers changing compliance-service. **Question:** which component of compliance-service does what, and how do screening requests, decisions and review records move?

compliance-service screens addresses and transfers through Didit, turns each result into proceed, hold or refuse under the Compliance policy, and keeps the compliance record apart from the Exchange record. exchange-service only ever sees a decision. Paths below are relative to `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/`.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  EX["exchange-service<br/>[Container: Spring Boot]<br/>Guest and Ops APIs, Exchange Workflow"]:::container
  KIN[("compliance request topics<br/>[Topic: Kafka]<br/>compliance-deposit-screening-requests, compliance-address-screening-requests")]:::store
  KOUT[("compliance result topics<br/>[Topic: Kafka]<br/>compliance-deposit-screening-results, compliance-address-screening-results")]:::store
  DI["Didit<br/>[External system: screening vendor]<br/>Address and transfer risk"]:::external

  subgraph COS["compliance-service [Container: Spring Boot]"]
    O1["Screening Consumers<br/>[Component: Kafka consumers]<br/>Deposit and address screening requests"]:::component
    O2["Compliance Policy<br/>[Component: domain]<br/>Proceed, hold or refuse from the screening result"]:::component
    O3["Compliance Review<br/>[Component: domain]<br/>Operator review decisions, KYC document references"]:::component
    O4["Internal Compliance API<br/>[Component: REST controller]<br/>Recipient Address screening, compliance record"]:::component
    O5["Didit Adapter<br/>[Component: HTTP client]<br/>Didit screening calls"]:::component
    O6["Compliance Outbox<br/>[Component: transactional outbox]<br/>Publishes screening decisions"]:::component
  end

  DBO[("compliance_service<br/>[Store: MySQL]<br/>Screenings, review decisions, KYC references")]:::store

  EX -- "DepositScreeningRequest, AddressScreeningRequest [Kafka]" --> KIN
  KIN -- "Screening requests [Kafka]" --> O1
  O1 -- "Deposit or Refund Address to screen, with its reference" --> O2
  EX <-- "Address to screen, review decision, KYC link / screening decision, compliance record [HTTP /internal]" --> O4
  O4 -- "Recipient Address or return destination to screen" --> O2
  O4 -- "Review decision, KYC document link" --> O3
  O2 -- "Address or transfer to screen" --> O5
  O5 <-- "Screening request / risk result [HTTPS]" --> DI
  O5 -- "Screening result" --> O2
  O2 -- "Decision" --> O4
  O3 -- "Review record" --> O4
  O2 -- "DepositScreeningDecision, AddressScreeningDecision" --> O6
  O6 -- "Screening decisions [Kafka]" --> KOUT
  KOUT -- "Screening decisions [Kafka]" --> EX
  O2 --- DBO
  O3 --- DBO
```

| Shape / style | Meaning |
|---|---|
| Rectangle, teal | Component of compliance-service |
| Rectangle, blue | Neighbouring container we build |
| Cylinder, green | Kafka topics, or the service's own database (undirected line: only this service touches it) |
| Rectangle, dashed border | External system |
| Box titled `compliance-service [Container]` | The container; nesting means *contains* |
| Solid arrow | Data flow, pointing the way the data moves |
| Two-headed arrow | Both directions; the label reads `out / in` from the left-hand element |
| `[HTTP /internal]` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `[Kafka]` | Asynchronous event; compliance-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)). Consumed topics have `-dlt` dead-letter topics. |

## Narrative

Follow **a screening decision**. Two paths reach the Compliance Policy (O2). At creation, and when an operator returns an Unassigned or Extra deposit, exchange-service needs an answer at once: it calls `POST /internal/v1/screenings/recipient-address` on the Internal Compliance API (O4). Inside an Exchange, the Workflow asks through Kafka: a `DepositScreeningRequest` for a confirmed deposit, or an `AddressScreeningRequest` for the Refund Address before a refund. The Screening Consumers (O1) take those. Either way O2 checks whether the reference is already on record, and if not, has the Didit Adapter (O5) screen the address or transfer. It maps the risk result to proceed, hold or refuse under the configured Compliance policy and keeps the result in the compliance record. A Kafka request's decision goes out through the Compliance Outbox (O6) once per request. When an operator decides a held review in the Ops Console, exchange-service records the decision (release or refund) and any KYC document link in the Compliance Review (O3) through `POST /internal/v1/compliance-records/{exchangeId}/review-decisions` and `/kyc-documents` before the Workflow applies it. The operator reads the whole record from `GET /internal/v1/compliance-records/{exchangeId}`.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| O1 Screening Consumers | Component | observed | `application/stream/DepositScreeningRequestConsumer.java`, `AddressScreeningRequestConsumer.java` |
| O2 Compliance Policy | Component | observed | `domain/screening` (policy in `domain/screening/model/core/CompliancePolicy.java`) |
| O3 Compliance Review | Component | observed | `domain/review` |
| O4 Internal Compliance API | Component | observed | `application/controller/screening/InternalScreeningController.java`, `application/controller/record/InternalComplianceRecordController.java` |
| O5 Didit Adapter | Component | observed | `infrastructure/client/didit` |
| O6 Compliance Outbox | Component | observed | `infrastructure/stream` |
| Return destination screened over HTTP | Data flow | observed | `unassigned-deposits` spec; `UnassignedDepositReturnService` uses `AddressScreening`, implemented by `ComplianceServiceScreeningAdapter` |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
