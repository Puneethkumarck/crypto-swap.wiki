# Level 3: local sandbox

**Reader:** whoever runs crypto-swap on a laptop for manual testing. **Question:** what runs where, on which port, and who connects to what?

Sources: `local/compose.yaml`, `local/proxy/nginx.conf`, `local/sandbox.sh`, `local/README.md`, `local/mysql/01-databases.sh`, `local/sandbox.env.example`, each service's `application.yml` and `application-local.yml` (all **observed**, as committed on this branch). Laptop use only (#220).

`local/sandbox.sh up` starts the compose stack, builds the five boot jars from the working tree, starts each jar on the host with `SPRING_PROFILES_ACTIVE=local`, waits for each `/actuator/health`, then starts the website's dev server.

![Local sandbox as six layers: developer, entry points, host processes for website and exchange-service, host processes for the four domain services, the compose project, vendor test environments](img/dep_l3_local.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer opens connections to the one below it |
| Box | An element: name, [type: technology], what it holds or does |
| Box directly under another | The lower box is what the upper one connects to, unless a strip chip, the box's own text or the Connections table names another source |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the port or route |
| Chips in a box | Ports (`application : management`), routes or targets the element holds |
| Dashed border | External system, reached over the internet |
| Dashed frame in a band | A resource that holds the boxes: the host OS (macOS or Linux) for the host processes, and the compose project |
| Colour | Blue: our code, a service jar or the website. Green and amber: the domain services, as in the context view; green also the MySQL store. Purple: platform containers. Teal: the ingress. Grey: personas, vendors and their stand-ins |
| Each service | Every service opens that connection (`DATABASE_HOST=localhost`, `KAFKA_BOOTSTRAP_SERVERS` default `localhost:9092`) |

## Connections

Each row is one connection, from the element that opens it to its target. Rows that skip a layer or go upward are only here.

| From | To | Route | Protocol, port |
|---|---|---|---|
| Developer as Guest | proxy | Pages and `/v1/guest` | HTTP 3100 |
| proxy | website | `/` to `host.docker.internal:3000` | HTTP |
| proxy | exchange-service | `/v1/` to `host.docker.internal:8070`, sets `X-Client-IP` | HTTP |
| Developer as Operator | exchange-service, bypassing proxy | `/ops/v1` with Bearer key | HTTP 8070 |
| Developer | temporal | Temporal UI | HTTP 8233 |
| Developer | binance-stub | Stub switches | HTTP 8090 |
| Developer | `local/sandbox.sh` | `up`, `status`, `down` | Runs the script |
| `local/sandbox.sh` | Each service | Health | HTTP 9070 to 9074 |
| BitGo test environment | Tunnel | Webhook | HTTPS |
| Tunnel | custody-service, bypassing proxy | `/webhooks/bitgo/transfers` | HTTP 8071 |
| exchange-service | custody, venue, ledger, compliance | `/internal/v1` | HTTP 8071, 8072, 8073, 8074 |
| exchange-service | temporal | Worker, client | gRPC 7233 |
| Each service | kafka | Produce and consume | Kafka 9092 |
| Each service | mysql | Own database | JDBC 3307 |
| custody-service | bitgo-express | Wallet calls | HTTP 3080 |
| bitgo-express | BitGo test environment | BitGo API | HTTPS |
| venue-service | binance-stub | Binance REST | HTTP 8090 |
| binance-stub | Ethereum Hoodi public RPC | Deposit amounts by tx hash | HTTPS JSON-RPC |
| compliance-service | Didit sandbox | Screening | HTTPS |
| exchange-service | Postmark API, test token | Email notice | HTTPS |

## Ports

| Port on the host | What answers | Opened by |
|---|---|---|
| 3100 | nginx: one origin for the website and `/v1/` (ADR-0023) | Browser |
| 3000 | `next dev` | nginx |
| 8070 to 8074 | Application port of exchange, custody, venue, ledger, compliance | nginx (8070), exchange-service (8071 to 8074), the tunnel (8071), the developer as Operator (8070) |
| 9070 to 9074 | Management port, `/actuator/health`, `/actuator/prometheus` (ADR-0018) | `sandbox.sh` |
| 3307 | MySQL (container 3306) | Each service |
| 9092 | Kafka | Each service |
| 7233, 8233 | Temporal frontend, Temporal UI | exchange-service; browser |
| 3080 | BitGo Express, `BITGO_ENV=test` | custody-service |
| 8090 | Binance stub | venue-service; developer (switches) |

## Narrative

The browser opens **http://localhost:3100**. nginx sends `/v1/` to exchange-service and everything else to the website. It overwrites `X-Client-IP` with the caller's address, as the production ingress must (ADR-0027). Every request through the proxy comes from one address, so creation limits need raising for a test day (`local/README.md`).

The sandbox differs from the production target in four ways (**observed**):

- **Webhooks bypass nginx.** BitGo reaches custody-service through a tunnel the developer starts, straight to port 8071. Without `BITGO_WEBHOOK_BASE_URL` no webhook is registered and no deposit is seen.
- **The Operator calls port 8070 directly.** nginx has no `/ops/` rule; `/ops/v1` sent to 3100 would reach the website.
- **nginx forwards `/v1/`, wider than `/v1/guest/**`.** exchange-service still refuses any path outside its pinned lists with 401, so nothing more is exposed, but the edge rule is not ADR-0017's.
- **Every port is on localhost.** There is no private network; the laptop is the boundary.

Vendors: BitGo is its real test environment, with Hoodi testnet Ether and test tokens. Didit is its real sandbox. Postmark accepts mail with the test token and delivers none. Binance is a stub: prices from tables, orders filled at the table price, withdrawals completed after 20 seconds with a made-up hash, so payouts are not real. BTC cannot run, because the services accept only mainnet BTC addresses.

Data stays in two named volumes, `mysql-data` and `temporal-data`, across `down` and `up`. Logs and evidence go to `local/.run/`.

## Open questions

1. Should the sandbox route `/webhooks/bitgo/**` through nginx, so the tunnel reaches the same one-origin edge production will have?
2. Should nginx forward only `/v1/guest/`, to match ADR-0017 exactly?
3. `bitgo/express:latest` is unpinned and amd64-only. Pin a version?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
