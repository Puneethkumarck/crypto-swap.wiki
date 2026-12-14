# Level 3: production (target)

> **Decided, not built.** crypto-swap v1 is not deployed (README). This view draws only what ADRs require of a deployment. Every provider and product is **open**; see the open questions. Nothing here is observed running.

**Reader:** operations and security reviewers. **Question:** what must a production deployment guarantee, and who may connect to what?

Sources: ADR-0005, ADR-0012, ADR-0015, ADR-0017, ADR-0018, ADR-0023, ADR-0025, ADR-0027, and the services' base `application.yml` (ports and environment variables, **observed**). Where an older ADR (0008, 0010) says Postgres, SQS, SNS or "the platform is AWS", the later ADRs 0010, 0014 and 0015 replace it; this view uses the later text.

![Production target as six layers: internet, edge, the private network's website and exchange-service, the four domain services, BitGo Express, Kafka and MySQL, then outbound vendors and Temporal Cloud](img/dep_l3_production_target.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer opens connections to the one below it |
| Box | An element: name, [type: technology], what it holds or does |
| Box directly under another | The lower box is what the upper one connects to, unless a strip chip, the box's own text or the Connections table names another source |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the route or what is sent |
| Chips in a box | Routes the element forwards, ports (app 8080, management 8081), or databases |
| Dashed frame in a band | The private network: no inbound from the internet. Layers 3 to 5 are inside it; the probes and the scraper, drawn in layer 2, are inside it too |
| Dashed border | External system |
| `UNDECIDED` | Required by an ADR, but no product or provider chosen. The whole environment sits with a hosting provider that is `UNDECIDED` |
| Colour | Blue: our code. Green and amber: the domain services, as in the context view; green also the store. Purple: platform resources we would run. Teal: the ingress and the operators' way in. Grey: personas and external systems |

## Connections

Each row is one connection, from the element that opens it to its target. Rows that skip a layer are only here.

| From | To | Route | Protocol, port |
|---|---|---|---|
| Guest | Ingress | Pages and `/v1/guest/**` | HTTPS 443 |
| BitGo | Ingress | `/webhooks/bitgo/**` | HTTPS 443 |
| Ingress | website | Every other path | HTTP |
| Ingress | exchange-service | `/v1/guest/**` | HTTP 8080 |
| Ingress | custody-service | `/webhooks/{vendor}/**` | HTTP 8080 |
| Operator | VPN or bastion | Joins | VPN or SSH |
| VPN or bastion | exchange-service | `/ops/v1/**` with Bearer key | HTTP 8080 |
| exchange-service | custody, venue, ledger, compliance | `/internal/v1/**` | HTTP 8080 |
| Each service | Kafka | Produce, consume | Kafka |
| Each service | MySQL 8.4 | Its own database: `exchange_service`, `custody_service`, `venue_service`, `ledger_service`, `compliance_service` | JDBC 3306 |
| Probes and metrics scraper | Every service | health, prometheus | HTTP 8081 |
| exchange-service | Temporal Cloud | Worker and client | gRPC over TLS, outbound |
| custody-service | BitGo Express | Wallet calls | HTTP |
| BitGo Express | BitGo | BitGo API | HTTPS, outbound |
| venue-service | Binance | REST | HTTPS, outbound |
| compliance-service | Didit | Screening | HTTPS, outbound |
| exchange-service | Postmark | Email notice | HTTPS, outbound |

## What the ADRs require

| Requirement | ADR | Where it shows in the diagram |
|---|---|---|
| The ingress serves the website and the public routes on one origin. No CORS | 0023 | Ingress box, three route chips |
| The ingress forwards only `/v1/guest/**` and `/webhooks/{vendor}/**` to services. No service port is reachable from outside the private network. A deployment that cannot promise this must not run v1 | 0012, 0017 | Only two of the ingress's route chips name a service; layers 3 to 5 sit in the private network frame |
| Service-to-service calls use `/internal/v1/**`, admitted by the network alone, with no credential | 0017 | Strip between layers 3 and 4 |
| Operators reach `/ops/v1/**` only from the private network (VPN or bastion), and each call carries a key whose SHA-256 is in `OPS_OPERATORS` | 0025 | Operator above the VPN or bastion box |
| The actuator answers only on the management port (`MANAGEMENT_PORT`, default 8081). The ingress never routes there; only probes and the scraper reach it | 0018 | Probes, scraper box; `8081` chips on each service |
| The ingress strips any client `X-Client-IP` and writes the address it accepted the connection from. exchange-service refuses a creation request without it | 0027 | Ingress box |
| Production uses Temporal Cloud | 0005 | Temporal Cloud box |
| No AWS service and no OAuth2. Secrets come from environment variables | 0015 | Not drawn: how they are supplied is open |
| Each service owns its database; no service reads another's tables | 0008 | Five database chips on MySQL; Connections table |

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
