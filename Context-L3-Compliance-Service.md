# Level 3: compliance-service components

**Reader:** developers changing compliance-service. **Question:** which component of compliance-service does what, and how do screening requests, decisions and review records move?

compliance-service screens addresses and transfers through Didit, turns each result into proceed, hold or refuse under the Compliance policy, and keeps the compliance record apart from the Exchange record. exchange-service only ever sees a decision. Paths below are relative to `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/`.

![compliance-service components in five hexagonal layers: callers (exchange-service, Kafka request topics), inbound adapters (Internal Compliance API, Screening Consumers), domain (Compliance Review, Compliance Policy), outbound adapters (Didit Adapter, Compliance Outbox), dependencies (the compliance_service database, Didit, Kafka result topics)](img/ctx_l3_compliance_service.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Box in the middle layers | A component of compliance-service; the type line starts with its ID (O1–O6) from [component-map.md](Context-Component-Map) |
| Kafka at the top and at the bottom | The topics the service reads sit with the callers; the topics it writes, which exchange-service reads, sit with the dependencies |
| Database box | The service's own database: only this service touches it |
| `HTTP /internal` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `Kafka` | Asynchronous event; compliance-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)). Consumed topics have `-dlt` dead-letter topics. |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | exchange-service → compliance request topics | `DepositScreeningRequest`, `AddressScreeningRequest` on `compliance-deposit-screening-requests`, `compliance-address-screening-requests` | Kafka |
| 2 | Request topics → O1 Screening Consumers | Screening requests | Kafka |
| 3 | O1 → O2 Compliance Policy | Deposit or Refund Address to screen, with its reference | in process |
| 4 | exchange-service ↔ O4 Internal Compliance API | Out: address to screen, review decision, KYC link. Back: screening decision, compliance record | HTTP `/internal` |
| 5 | O4 → O2 | Recipient Address or return destination to screen | in process |
| 6 | O4 → O3 Compliance Review | Review decision, KYC document link | in process |
| 7 | O2 → O5 Didit Adapter | Address or transfer to screen | in process |
| 8 | O5 ↔ Didit | Out: screening request. Back: risk result | HTTPS |
| 9 | O5 → O2 | Screening result | in process |
| 10 | O2 → O4 | Decision | in process |
| 11 | O3 → O4 | Review record | in process |
| 12 | O2 → O6 Compliance Outbox | `DepositScreeningDecision`, `AddressScreeningDecision` | in process |
| 13 | O6 → compliance result topics (`compliance-deposit-screening-results`, `compliance-address-screening-results`) | Screening decisions | Kafka |
| 14 | Result topics → exchange-service | Screening decisions | Kafka |
| 15 | O2, O3 — compliance_service | Screenings, review decisions, KYC references | MySQL |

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
