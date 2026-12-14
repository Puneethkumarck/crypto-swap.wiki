# Deployment viewpoint

**Question:** where does each part of crypto-swap run, on which provider's resources, and who opens a connection to what?

**Audience:** operations, security reviewers and technical leads. Level 1 is for anyone choosing providers; level 3 is for whoever runs an environment.

Environment names are the development viewpoint's: **Local sandbox**, **Workstation build**, **CI**, **Production**. Workstation build and CI have the same shape, so they share one column and one level 3 view.

Each fact is tagged **observed** (read in the file named) or **assumed** (inferred, not written anywhere). crypto-swap v1 is **not deployed and not audited** (README). Two environments exist: the **local sandbox** and **CI**. The third, **production**, is a **target**: only what the ADRs require is drawn, and every provider choice is an open question.

| File | Level | Shows |
|---|---|---|
| [README.md](Deployment) | 1, 2 | Provider landscape, environment allocation, trace table |
| [l3-local.md](Deployment-L3-Local) | 3 | The local sandbox: compose stack, host processes, vendor test environments, ports |
| [l3-ci.md](Deployment-L3-CI) | 3 | CI on GitHub Actions and the same-shape Workstation build (`make check` gate): Testcontainers and WireMock |
| [l3-production-target.md](Deployment-L3-Production-Target) | 3 | Production as the ADRs decide it. **Decided, not built** |

## Level 1: provider landscape

![Provider landscape as four layers: people, what the system runs on, vendors, what delivers and administers it](img/dep_readme_1.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One group of providers: what the system runs on, its vendors, what delivers and administers it |
| Box | A provider or external system: name, [type], what it supplies |
| Chips in a persona box | The providers that persona works with. Access routes start at level 3 |
| Chips in a provider box | What it holds or supplies |
| Dashed strip between layers | How the upper layer relates to the lower one |
| Amber | A provider of infrastructure or tooling that we run or administer |
| Dashed border | External system: a vendor, or a service we use as supplied (Temporal Cloud, registries, the tunnel) |
| Grey, solid border | Persona, as in the context view |
| `UNDECIDED` | No choice made; see open questions |

### Narrative

Today crypto-swap runs on a **developer laptop** and on **GitHub Actions** runners. Both pull images from **Docker Hub** and libraries from public registries. On the laptop it talks to the **vendors' test environments**: BitGo's test environment, Didit's sandbox, and Postmark with its test token. Binance is a local stub, because Binance's Spot testnet lacks the wallet endpoints venue-service calls (`local/README.md`, **observed**). CI talks to no vendor; WireMock stands in for all four (**observed**).

Production needs a hosting provider for the ingress, the private network, the services, MySQL and Kafka. None is chosen. ADR-0015 rules out AWS services and OAuth2 for v1, and ADR-0005 names **Temporal Cloud** for production. Nothing else about the provider is decided.

## Level 2: environment allocation

![Environment allocation: columns for local sandbox, workstation build and CI, production target; layers for code, platform, vendors, shared images and shared source](img/dep_readme_2.svg)

| Notation | Meaning |
|---|---|
| Column, with a dashed frame and its label in layer 1 | One environment. Workstation build and CI share one column |
| Numbered band | One kind of resource, the same for every environment |
| Box | A resource: name, [type], what it holds |
| Chips in a box | What the resource runs, or which environments use it |
| Blue | Where our own code runs |
| Purple | Platform resources we run but do not write, and the resources shared by all |
| Dashed border | Vendor accounts, their stand-ins, or a supplied service (Temporal Cloud) |
| `observed` | Observed use of a shared resource |
| `target` | Target use; nothing deploys today |
| `UNDECIDED` | No choice made; see open questions |

### Narrative

Only two things are shared across environments: the source repository and the pinned image tags of MySQL, Kafka and Temporal. Everything that holds data or credentials is separate. The sandbox runs one MySQL and one Kafka for all five services. CI starts fresh containers for each test suite and throws them away. Production would hold its own databases, cluster, Temporal Cloud namespace and live vendor accounts. The workstation gate and CI have the same shape, so they are one column.

### Shared or separate

| Resource | Local sandbox | Workstation build and CI | Production target | Decision |
|---|---|---|---|---|
| Source | Working tree, any branch | `main` (CI) or the branch (gate) | Not decided | Shared repository (**observed**) |
| Container images | Same tags as tests, from `local/compose.yaml` | Tags from `gradle.properties` | ADR-0010: test images match production engine versions | Shared tags for MySQL, Kafka, Temporal (**observed**) |
| MySQL | One server, five databases, five users (`local/mysql/01-databases.sh`) | A container per test suite | Five databases (ADR-0008); server layout **open** | Separate per environment |
| Kafka | One broker, all topics | A container per test suite | One cluster (**assumed**) | Separate per environment |
| Temporal | Dev server, file-backed volume | Dev server container (exchange-service only) and the in-process time-skipping environment (unit tests) | Temporal Cloud (ADR-0005) | Separate per environment |
| BitGo | Test environment, own enterprise and Hoodi wallets | WireMock | Production enterprise | Separate accounts (**assumed** for production) |
| Binance | Local stub | WireMock | Production account | Separate |
| Didit | Sandbox key (`sk_test_`) | WireMock | Production key | Separate |
| Postmark | Test token `POSTMARK_API_TEST` | WireMock | Production server token | Separate |
| Secrets | `~/.crypto-swap-sandbox.env`, outside the repo, `chmod 600` | None; the workflow has no secrets | Environment variables (ADR-0015); source **open** | Separate |
| Operator keys | `ops-local` in `application-local.yml` | Test fixtures | `OPS_OPERATORS` from configuration (ADR-0025) | Separate |
| Build cache | `~/.gradle/caches` on the laptop | GitHub Actions cache, saved by each run on `main` | n/a | Separate; CI shares one cache across its runs |

## Trace

Each context component, store and platform container maps to one resource per environment. Ports in the local column are `application:management`.

| Components | Container | Local sandbox | Workstation build and CI | Production target |
|---|---|---|---|---|
| W1, W2, W3, W4, W5 | website | `next dev` on the host, port 3000, behind nginx on 3100 | Vitest in jsdom and `next build`, in the Gradle JVM's npm task | Next.js server behind the ingress; hosting **open** |
| E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, E13, E14, E15, E16, E17, E18, E19 | exchange-service | Host JVM, 8070:9070 | Test JVM (Spring context in integration and business tests) | Service on the private network, 8080:8081 |
| C1, C2, C3, C4, C5, C6, C7, C8 | custody-service | Host JVM, 8071:9071 | Test JVM | Service on the private network, 8080:8081; webhooks through the ingress |
| V1, V2, V3, V4, V5, V6 | venue-service | Host JVM, 8072:9072 | Test JVM | Service on the private network, 8080:8081 |
| L1, L2, L3, L4 | ledger-service | Host JVM, 8073:9073 | Test JVM | Service on the private network, 8080:8081 |
| O1, O2, O3, O4, O5, O6 | compliance-service | Host JVM, 8074:9074 | Test JVM | Service on the private network, 8080:8081 |
| exchange_service, custody_service, venue_service, ledger_service, compliance_service | Stores | Compose `mysql`, host port 3307 | One MySQL container per test suite | Five databases on MySQL 8.4; layout **open** |
| Kafka | Platform | Compose `kafka`, 9092 | One Kafka container per test suite | Kafka cluster; provider **open** |
| Temporal | Platform | Compose `temporal`, 7233, UI 8233 | Dev server container for exchange-service; time-skipping environment in unit tests | Temporal Cloud namespace (ADR-0005) |
| Ingress | Platform | Compose `proxy` (nginx), 3100 | None | One-origin ingress (ADR-0017, ADR-0023, ADR-0027); provider **open** |
| BitGo Express | Vendor proxy | Compose `bitgo-express`, 3080 | None; WireMock stands in for it | **Open**; custody-service needs one at `BITGO_EXPRESS_URL` |
| BitGo, Binance, Didit, Postmark | External | BitGo test, Binance stub (8090), Didit sandbox, Postmark test token | WireMock | Production accounts |

Personas: the Guest and the Operator are the context view's. In the sandbox the developer plays both.

## Open questions

These need an answer from operations before production can be drawn as built.

1. **Hosting provider.** Where do the ingress, the private network, the services, MySQL and Kafka run? ADR-0015: v1 uses no AWS service, and the team "would rather run v1 without a cloud account" than carry one for secrets alone.
2. **Ingress product.** Which ingress serves one origin (ADR-0023), forwards only `/v1/guest/**` and `/webhooks/{vendor}/**` (ADR-0017), terminates TLS, and strips and sets `X-Client-IP` (ADR-0027)?
3. **Private network and operator access.** VPN or bastion for operators (ADR-0025)? Who may reach the management ports (ADR-0018)?
4. **Temporal Cloud connection.** `TemporalConfiguration` sets only a target and a namespace, with no TLS client certificate or API key (**observed**). Temporal Cloud needs one of them. Who adds it, and where does the credential live?
5. **Secrets.** ADR-0015 says environment variables; nothing says what fills them (BitGo token and passphrases, Didit key, Postmark token, database passwords, `OPS_OPERATORS`).
6. **BitGo Express placement.** It signs with wallet passphrases. Does it run as a sidecar of custody-service, on its own host in the private network, or is BitGo's hosted API used?
7. **MySQL layout.** One server with five databases and five users, or a server per service? ADR-0008 requires only that no service reads another's tables.
8. **Kafka.** Managed or self-run; one cluster for all environments with `RESOURCE_NAME_PREFIX`, or one per environment? Only venue-service and ledger-service topics take the prefix.
9. **Deployable artifact.** No Dockerfile exists. Boot jars on a VM, or images? Which registry?
10. **Observability.** ADR-0018 exposes health and Prometheus on the management port. Which scraper, which alerting, and where do logs go?
11. **Vendor checks in CI.** `harness.md` mentions vendor sandboxes in CI with stored secrets; the workflow has none (#47).

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
