# Level 2: containers

**Reader:** technical leads. **Question:** which runtime owns which responsibility and which data, and how do they talk?

The services are split only where there is an outside vendor or an audit boundary (ADR-0008). Each service owns its own MySQL database. They talk asynchronously through Kafka via each publisher's transactional outbox (ADR-0014), plus a few synchronous reads under `/internal/v1/**` that only the private network admits (ADR-0017).

```mermaid
flowchart TB
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  G(["Guest<br/>[Persona]"]):::person
  O(["Operator<br/>[Persona]"]):::person

  subgraph CSYS["crypto-swap [Software system]"]
    ING["Ingress<br/>[Container: platform, nginx locally]<br/>One origin; forwards only public routes"]:::infra
    WEB["website<br/>[Container: Next.js 16]<br/>Exchange form, status page, tracker"]:::container
    EX["exchange-service<br/>[Container: Spring Boot]<br/>Guest and Ops APIs, Estimator,<br/>Exchange Workflow, notices"]:::container
    CU["custody-service<br/>[Container: Spring Boot]<br/>Deposit Address pool, deposits, transfers"]:::container
    VE["venue-service<br/>[Container: Spring Boot]<br/>Quotes, funding, Venue Orders, withdrawals"]:::container
    LE["ledger-service<br/>[Container: Spring Boot]<br/>Double-entry Postings and balances"]:::container
    CO["compliance-service<br/>[Container: Spring Boot]<br/>Screening, policy, compliance record"]:::container
    K[("Kafka<br/>[Container: message broker]<br/>Request and result topics, DLTs")]:::infra
    T["Temporal<br/>[Container: workflow engine]<br/>Exchange and Extra Deposit Workflows"]:::infra
    DBX[("exchange_service<br/>[Store: MySQL]")]:::store
    DBC[("custody_service<br/>[Store: MySQL]")]:::store
    DBV[("venue_service<br/>[Store: MySQL]")]:::store
    DBL[("ledger_service<br/>[Store: MySQL]")]:::store
    DBO[("compliance_service<br/>[Store: MySQL]")]:::store
  end

  BG["BitGo<br/>[External system]"]:::external
  BN["Binance<br/>[External system]"]:::external
  DI["Didit<br/>[External system]"]:::external
  PM["Postmark<br/>[External system]"]:::external

  G -- "Pages; /v1/guest requests [HTTPS]" --> ING
  ING -- "Pages [HTTP]" --> WEB
  ING -- "/v1/guest/** [HTTP]" --> EX
  BG -- "/webhooks/bitgo/** transfer hint [HTTPS]" --> ING
  ING -- "Webhook [HTTP]" --> CU
  O -- "/ops/v1/** with operator key [HTTP, private network]" --> EX

  EX -- "Deposit Address, address checks, network fees [HTTP /internal]" --> CU
  EX -- "Estimates, funding address [HTTP /internal]" --> VE
  EX -- "Address screening, compliance record [HTTP /internal]" --> CO
  EX -- "Postings for Ops [HTTP /internal]" --> LE

  EX -- "Requests: transfer, address release, watch, Venue Order,<br/>withdraw, posting, screening [Kafka]" --> K
  K -- "Results: deposits, transfers, credits, fills,<br/>withdrawals, postings, decisions [Kafka]" --> EX
  CU <-->|"Transfer requests / deposit and transfer results [Kafka]"| K
  VE <-->|"Commands / settled events [Kafka]"| K
  LE <-->|"Posting requests / results [Kafka]"| K
  CO <-->|"Screening requests / decisions [Kafka]"| K

  EX -- "Start, signal, Activity tasks [gRPC]" --> T
  EX --- DBX
  CU --- DBC
  VE --- DBV
  LE --- DBL
  CO --- DBO

  CU -- "Addresses, sends, transfer look-ups [HTTPS via BitGo Express]" --> BG
  VE -- "Prices, Venue Orders, withdrawals, deposit history [HTTPS]" --> BN
  CO -- "Screening [HTTPS]" --> DI
  EX -- "Email notice [HTTPS]" --> PM
```

| Shape / style | Meaning |
|---|---|
| Stadium, grey | Persona |
| Rectangle, blue | Container that we build (a service or the website) |
| Amber | Platform container we run but do not write (ingress, Kafka, Temporal) |
| Cylinder, green | A service's own database; only that service touches it (undirected line) |
| Dashed border | External system |
| `[HTTP /internal]` | Synchronous call under `/internal/v1/**`, admitted by the private network (ADR-0017). Drawn from the caller; the label names what comes back |
| `[Kafka]` | Asynchronous event, written through the publisher's outbox (ADR-0014) |
| Two-headed arrow | Both directions; the label lists each direction as `out / in` |

## Ownership

| Container | Owns this data | Talks to vendors |
|---|---|---|
| website | Nothing persistent; the browser keeps the action secret (ADR-0009, ADR-0012) | none |
| exchange-service | Exchanges, Stages, action tokens, notices, creation limits and pauses, operator actions, Unassigned and Extra deposits, Write-offs, outbox | Postmark |
| custody-service | Deposit Address pool and slots, deposits, transfers and their claims | BitGo |
| venue-service | Deposit watches, Venue Orders, withdrawals and their claims | Binance |
| ledger-service | Postings and balances | none |
| compliance-service | Screenings, review decisions, KYC document references, the compliance record | Didit |

## Narrative

The Guest's browser talks to one origin (ADR-0023). The ingress sends pages to the **website** and `/v1/guest/**` to **exchange-service**. It forwards BitGo's webhook to **custody-service** and nothing else (ADR-0012, ADR-0017). exchange-service is the only service that knows what an Exchange is. Its **Exchange Workflow** on **Temporal** (ADR-0005) asks the other services for work by publishing request events to **Kafka** (ADR-0024). It learns the outcomes when the result events come back as Workflow signals. custody-service, venue-service and compliance-service each wrap one vendor and hold that vendor's credentials. **ledger-service** has no vendor; it is the audit boundary for money. The Operator reaches only exchange-service's Ops Console API, admitted by an operator key (ADR-0025).

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
