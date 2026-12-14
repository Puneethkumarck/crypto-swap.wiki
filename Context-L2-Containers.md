# Level 2: containers

**Reader:** technical leads. **Question:** which runtime owns which responsibility and which data, and how do they talk?

The services are split only where there is an outside vendor or an audit boundary (ADR-0008). Each service owns its own MySQL database. They talk asynchronously through Kafka via each publisher's transactional outbox (ADR-0014), plus a few synchronous reads under `/internal/v1/**` that only the private network admits (ADR-0017).

![crypto-swap containers as six layers: people, front door, applications, platform, domain services, outside world](img/ctx_l2_containers.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |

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
