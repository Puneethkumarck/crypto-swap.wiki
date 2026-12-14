# Level 3: production (target)

> **Decided, not built.** crypto-swap v1 is not deployed (README). This view draws only what ADRs require of a deployment. Every provider and product is **open**; see the open questions. Nothing here is observed running.

**Reader:** operations and security reviewers. **Question:** what must a production deployment guarantee, and who may connect to what?

Sources: ADR-0005, ADR-0012, ADR-0015, ADR-0017, ADR-0018, ADR-0023, ADR-0025, ADR-0027, and the services' base `application.yml` (ports and environment variables, **observed**). Where an older ADR (0008, 0010) says Postgres, SQS, SNS or "the platform is AWS", the later ADRs 0010, 0014 and 0015 replace it; this view uses the later text.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  G(["Guest<br/>[Persona: external]<br/>Browser"]):::person
  O(["Operator<br/>[Persona: internal]"]):::person
  BG["BitGo<br/>[External system]<br/>Webhooks and wallet API"]:::external

  subgraph PROV["Hosting provider, UNDECIDED [Environment: production target]"]
    ING["Ingress<br/>[Container: platform, product UNDECIDED]<br/>One origin, HTTPS, sets X-Client-IP"]:::infra
    VPN["VPN or bastion<br/>[Resource: UNDECIDED]"]:::infra
    subgraph PRIV["Private network [Resource: no inbound from the internet]"]
      WEB["website<br/>[Container: Next.js server]<br/>W1 to W5"]:::container
      EX["exchange-service<br/>[Container: Spring Boot]<br/>E1 to E19; app 8080, management 8081"]:::container
      CU["custody-service<br/>[Container: Spring Boot]<br/>C1 to C8; app 8080, management 8081"]:::container
      VE["venue-service<br/>[Container: Spring Boot]<br/>V1 to V6; app 8080, management 8081"]:::container
      LE["ledger-service<br/>[Container: Spring Boot]<br/>L1 to L4; app 8080, management 8081"]:::container
      CO["compliance-service<br/>[Container: Spring Boot]<br/>O1 to O6; app 8080, management 8081"]:::container
      BX["BitGo Express<br/>[Container: vendor proxy, placement UNDECIDED]"]:::infra
      K[("Kafka<br/>[Container: platform, UNDECIDED]")]:::infra
      DB[("MySQL 8.4<br/>[Store: 5 databases, one per service]")]:::store
      MON["Probes and metrics scraper<br/>[Resource: UNDECIDED]"]:::infra
    end
  end

  TC["Temporal Cloud<br/>[External system: SaaS, ADR-0005]<br/>namespace TEMPORAL_NAMESPACE"]:::external
  BN["Binance<br/>[External system]"]:::external
  DI["Didit<br/>[External system]"]:::external
  PM["Postmark<br/>[External system]"]:::external

  G -- "Pages and /v1/guest/** [HTTPS 443]" --> ING
  BG -- "/webhooks/bitgo/** [HTTPS 443]" --> ING
  ING -- "Every other path [HTTP]" --> WEB
  ING -- "/v1/guest/** [HTTP 8080]" --> EX
  ING -- "/webhooks/{vendor}/** [HTTP 8080]" --> CU

  O -- "Joins [VPN or SSH]" --> VPN
  VPN -- "/ops/v1/** with Bearer key [HTTP 8080]" --> EX

  EX -- "/internal/v1/** [HTTP 8080]" --> CU
  EX -- "/internal/v1/** [HTTP 8080]" --> VE
  EX -- "/internal/v1/** [HTTP 8080]" --> LE
  EX -- "/internal/v1/** [HTTP 8080]" --> CO

  EX -- "Produce, consume [Kafka]" --> K
  CU -- "Produce, consume [Kafka]" --> K
  VE -- "Produce, consume [Kafka]" --> K
  LE -- "Produce, consume [Kafka]" --> K
  CO -- "Produce, consume [Kafka]" --> K
  EX -- "exchange_service [JDBC 3306]" --> DB
  CU -- "custody_service [JDBC 3306]" --> DB
  VE -- "venue_service [JDBC 3306]" --> DB
  LE -- "ledger_service [JDBC 3306]" --> DB
  CO -- "compliance_service [JDBC 3306]" --> DB

  MON -- "health, prometheus [HTTP 8081]" --> EX
  MON -- "health, prometheus [HTTP 8081], each service" --> CU

  EX -- "Worker and client [gRPC over TLS, outbound]" --> TC
  CU -- "Wallet calls [HTTP]" --> BX
  BX -- "BitGo API [HTTPS, outbound]" --> BG
  VE -- "REST [HTTPS, outbound]" --> BN
  CO -- "Screening [HTTPS, outbound]" --> DI
  EX -- "Email notice [HTTPS, outbound]" --> PM
```

| Shape / style | Meaning |
|---|---|
| `UNDECIDED` | Required by an ADR, but no product or provider chosen |
| Outer subgraph | The hosting provider and the production environment; inner subgraph is the private network |
| Blue | Our code |
| Amber | Platform resources we would run |
| Green cylinder | Store |
| Dashed border | External system |
| Arrow | Accesses: from the element that opens the connection to its target, with route and `[protocol port]` |
| `MON` arrows | Drawn to two services for space; the scraper reaches every service's 8081 |

## What the ADRs require

| Requirement | ADR | Where it shows above |
|---|---|---|
| The ingress serves the website and the public routes on one origin. No CORS | 0023 | One ingress, three targets |
| The ingress forwards only `/v1/guest/**` and `/webhooks/{vendor}/**` to services. No service port is reachable from outside the private network. A deployment that cannot promise this must not run v1 | 0012, 0017 | Only two service routes leave the ingress |
| Service-to-service calls use `/internal/v1/**`, admitted by the network alone, with no credential | 0017 | exchange-service to the other four |
| Operators reach `/ops/v1/**` only from the private network (VPN or bastion), and each call carries a key whose SHA-256 is in `OPS_OPERATORS` | 0025 | Operator through VPN |
| The actuator answers only on the management port (`MANAGEMENT_PORT`, default 8081). The ingress never routes there; only probes and the scraper reach it | 0018 | `MON` arrows |
| The ingress strips any client `X-Client-IP` and writes the address it accepted the connection from. exchange-service refuses a creation request without it | 0027 | Ingress card |
| Production uses Temporal Cloud | 0005 | Temporal Cloud |
| No AWS service and no OAuth2. Secrets come from environment variables | 0015 | Not drawn: how they are supplied is open |
| Each service owns its database; no service reads another's tables | 0008 | Five databases, one connection each |

## Configuration each service reads (observed)

| Service | Environment variables beyond `SERVER_PORT`, `MANAGEMENT_PORT`, `DATABASE_*`, `KAFKA_BOOTSTRAP_SERVERS`, `API_ERROR_DOCS_URL` |
|---|---|
| exchange-service | `TEMPORAL_TARGET`, `TEMPORAL_NAMESPACE`, `VENUE_SERVICE_URL`, `CUSTODY_SERVICE_URL`, `COMPLIANCE_SERVICE_URL`, `LEDGER_SERVICE_URL`, `OPS_OPERATORS`, `WEBSITE_URL`, `NOTIFIER_FROM_EMAIL`, `POSTMARK_URL` and token, `ESTIMATE_MARGIN`, timers and limits |
| custody-service | `BITGO_EXPRESS_URL`, `BITGO_WEBHOOK_BASE_URL` (the public origin), BitGo token, webhook secret, wallet IDs and passphrases |
| venue-service | `BINANCE_BASE_URL` (default `https://api.binance.com`), Binance key and secret, `RESOURCE_NAME_PREFIX` |
| ledger-service | `RESOURCE_NAME_PREFIX` |
| compliance-service | `DIDIT_BASE_URL` (default `https://verification.didit.me`), Didit key |
| website | `NEXT_PUBLIC_EXCHANGE_API_URL` stays unset, so the browser calls its own origin (ADR-0023); `NEXT_PUBLIC_SUPPORT_EMAIL` |

## Narrative

A Guest's browser reaches one origin. The ingress sends `/v1/guest/**` to exchange-service, `/webhooks/{vendor}/**` to custody-service, and every other path to the website. It writes `X-Client-IP`, which exchange-service's creation limits rely on.

Nothing else is reachable from the internet. The services, MySQL, Kafka and BitGo Express sit in a private network. The website is drawn there too, reached only through the ingress; no ADR places it, so that is **assumed**. exchange-service calls the other four on `/internal/v1/**`, with no credential, so the network is the only guard for those routes (ADR-0017). Operators join the private network first and then send their key. Probes and the metrics scraper reach the management ports, which the ingress never routes.

Outbound, exchange-service connects to Temporal Cloud as a worker and a client, and to Postmark. custody-service reaches BitGo through BitGo Express. venue-service reaches Binance, compliance-service reaches Didit.

**Gaps between the code and this target (observed):**

- `TemporalConfiguration` sets a target and namespace only. Temporal Cloud needs mTLS or an API key, which the code does not configure.
- No Dockerfile or deploy workflow exists.
- The ingress rules are written only for the local nginx, which differs (see [l3-local.md](Deployment-L3-Local)).

## Open questions

1. Hosting provider, ingress product and TLS certificates.
2. How the private network is enforced (security groups, network policy, separate VPC), and how operators join it.
3. Where BitGo Express runs, and who may reach it; it holds wallet passphrases.
4. Temporal Cloud authentication (mTLS certificate or API key), its namespace, region and retention, and who rotates the credential.
5. MySQL: managed or self-run; one server or five; backups and point-in-time recovery for the Ledger.
6. Kafka: managed or self-run; replication; topic creation (by the services or by operations); whether `RESOURCE_NAME_PREFIX` is used.
7. Secrets: what supplies the environment variables, and how a key is rotated or an operator revoked (ADR-0025 requires a redeploy).
8. How the website is served: `next start`, standalone output, or static export with a server.
9. Observability: scraper, dashboards, the alert on `messaging.dlq.messages`, and log storage.
10. Whether outbound traffic to vendors and Temporal Cloud leaves through fixed IP addresses that vendors can allow-list.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
