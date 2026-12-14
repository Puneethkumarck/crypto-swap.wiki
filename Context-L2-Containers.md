# Level 2: containers

**Reader:** technical leads. **Question:** which runtime owns which responsibility and which data, and how do they talk?

The services are split only where there is an outside vendor or an audit boundary (ADR-0008). Each service owns its own MySQL database. They talk asynchronously through Kafka via each publisher's transactional outbox (ADR-0014), plus a few synchronous reads under `/internal/v1/**` that only the private network admits (ADR-0017).

```mermaid
flowchart TB
  classDef person fill:#e5e7eb,stroke:#374151,color:#111
  classDef external fill:#f3f4f6,stroke:#6b7280,stroke-dasharray:4,color:#111
  classDef container fill:#dbeafe,stroke:#1e3a8a,color:#111
  classDef infra fill:#fef3c7,stroke:#92400e,color:#111
  classDef tier fill:#ffffff,stroke:#cbd5e1,color:#334155

  subgraph T1["1 · People"]
    direction LR
    G(["Guest<br/>[Persona]"]):::person
    O(["Operator<br/>[Persona]"]):::person
  end

  subgraph T2["2 · Front door — one origin"]
    ING["Ingress<br/>[nginx]<br/>forwards public routes only"]:::infra
  end

  subgraph T3["3 · Applications"]
    direction LR
    WEB["website<br/>[Next.js]<br/>form, status, tracker"]:::container
    EX["exchange-service<br/>[Spring Boot · MySQL]<br/>Guest API, Ops API, Estimator,<br/>Workflow, Notifier, Outbox"]:::container
  end

  subgraph T4["4 · Platform"]
    direction LR
    TMP["Temporal<br/>[workflow engine]<br/>durable timers"]:::infra
    K[("Kafka<br/>[broker]<br/>requests and results")]:::infra
  end

  subgraph T5["5 · Domain services — each owns its MySQL database"]
    direction LR
    subgraph MM["Money movers"]
      direction LR
      CU["custody-service<br/>[Spring Boot]<br/>Deposit Addresses, transfers"]:::container
      VE["venue-service<br/>[Spring Boot]<br/>terms, orders, withdrawals"]:::container
    end
    subgraph BC["Books and checks"]
      direction LR
      LE["ledger-service<br/>[Spring Boot]<br/>double-entry Postings"]:::container
      CO["compliance-service<br/>[Spring Boot]<br/>proceed, hold or refuse"]:::container
    end
  end

  subgraph T6["6 · Outside world — each vendor behind one service"]
    direction LR
    BG["BitGo<br/>[custody vendor]"]:::external
    BN["Binance<br/>[Venue]"]:::external
    DI["Didit<br/>[screening]"]:::external
    PM["Postmark<br/>[email]"]:::external
  end

  T1 ~~~ T2 ~~~ T3 ~~~ T4 ~~~ T5 ~~~ T6

  G -->|"1"| ING
  ING -->|"2 pages"| WEB
  ING -->|"3 /v1/guest"| EX
  O -->|"4 /ops/v1"| EX
  EX -->|"5 start, signal"| TMP
  EX ==>|"6 requests"| K
  K ==>|"7 commands"| T5
  EX -.->|"8 sync reads"| T5
  CU -->|"9"| BG
  VE -->|"10"| BN
  CO -->|"11"| DI
  EX -->|"12"| PM

  class T1,T2,T3,T4,T5,T6 tier
```

| Shape / style | Meaning |
|---|---|
| Numbered tier box | One layer. Layers run top to bottom, and every arrow points down, from the element that starts the interaction to the one it uses |
| Stadium, grey | Persona |
| Rectangle, blue | Container we build (a service or the website) |
| Rectangle or cylinder, amber | Platform we run but do not write (ingress, Temporal, Kafka) |
| Dashed border, grey | External system |
| Thin solid arrow | Synchronous call (HTTP, gRPC) |
| Thick arrow | Asynchronous Kafka message through the sender's outbox; results come back the same way |
| Dotted arrow | Synchronous read under `/internal/v1/**` |
| Arrow number | The row in the flow table below |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | Guest → Ingress | Pages and Guest API calls, one origin (ADR-0023) | HTTPS |
| 2 | Ingress → website | Pages | HTTP |
| 3 | Ingress → exchange-service | `/v1/guest/**`: Estimates, create, view, refund address, approval | HTTP |
| 4 | Operator → exchange-service | `/ops/v1/**` with an operator key, from the private network (ADR-0025) | HTTP |
| 5 | exchange-service → Temporal | Workflow start and signals; Temporal runs the Workflow and its Activities | gRPC |
| 6 | exchange-service → Kafka | Requests: transfer, address release, deposit watch, Venue Order, withdraw, Posting, screening. Results come back on result topics | Kafka |
| 7 | Kafka → domain services | Each service consumes its own request topics and publishes its results | Kafka |
| 8 | exchange-service → domain services | Deposit Address, address checks, network fees, venue terms, funding address, address screening, compliance record, Postings for Ops | HTTP `/internal/v1` |
| 9 | custody-service → BitGo | Addresses, sends, transfer look-ups. BitGo's webhook comes back in through the Ingress to `/webhooks/bitgo/**` | HTTPS |
| 10 | venue-service → Binance | Prices, Venue Orders, withdrawals, deposit history | HTTPS |
| 11 | compliance-service → Didit | Address and transfer screening | HTTPS |
| 12 | exchange-service → Postmark | Email notices (ADR-0028) | HTTPS |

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
