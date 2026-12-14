# Level 3: local sandbox

**Reader:** whoever runs crypto-swap on a laptop for manual testing. **Question:** what runs where, on which port, and who connects to what?

Sources: `local/compose.yaml`, `local/proxy/nginx.conf`, `local/sandbox.sh`, `local/README.md`, `local/mysql/01-databases.sh`, `local/sandbox.env.example`, each service's `application.yml` and `application-local.yml` (all **observed**, as committed on this branch). Laptop use only (#220).

`local/sandbox.sh up` starts the compose stack, builds the five boot jars from the working tree, starts each jar on the host with `SPRING_PROFILES_ACTIVE=local`, waits for each `/actuator/health`, then starts the website's dev server.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  G(["Developer as Guest<br/>[Persona: Guest]<br/>Browser"]):::person
  O(["Developer as Operator<br/>[Persona: Operator]<br/>curl with the ops-local key"]):::person
  DV(["Developer<br/>[Persona: employee]<br/>Runs and inspects the sandbox"]):::person

  subgraph LAPTOP["Developer laptop [Environment: local sandbox]"]
    subgraph HOSTP["Host processes [Resource: macOS or Linux]"]
      SB["local/sandbox.sh<br/>[Resource: script]"]:::component
      WEB["website<br/>[Container: Next.js dev server]<br/>W1 to W5, port 3000"]:::container
      EX["exchange-service<br/>[Container: Spring Boot jar]<br/>E1 to E19, 8070, management 9070"]:::container
      CU["custody-service<br/>[Container: Spring Boot jar]<br/>C1 to C8, 8071, management 9071"]:::container
      VE["venue-service<br/>[Container: Spring Boot jar]<br/>V1 to V6, 8072, management 9072"]:::container
      LE["ledger-service<br/>[Container: Spring Boot jar]<br/>L1 to L4, 8073, management 9073"]:::container
      CO["compliance-service<br/>[Container: Spring Boot jar]<br/>O1 to O6, 8074, management 9074"]:::container
    end
    subgraph DOCK["crypto-swap-local [Resource: Docker compose project]"]
      PX["proxy<br/>[Container: platform, nginx 1.29]<br/>Ingress, port 3100"]:::infra
      DB[("mysql<br/>[Store: MySQL 8.4]<br/>5 databases, host port 3307")]:::store
      K[("kafka<br/>[Container: platform, Kafka 4.4.0]<br/>port 9092")]:::infra
      T["temporal<br/>[Container: platform, Temporal dev server]<br/>7233, UI 8233"]:::infra
      BX["bitgo-express<br/>[Container: vendor proxy, amd64]<br/>port 3080"]:::infra
      BS["binance-stub<br/>[Container: Python stub]<br/>port 8090"]:::infra
    end
  end

  TUN["ngrok or cloudflared<br/>[External system: tunnel, optional]"]:::external
  BG["BitGo test environment<br/>[External system]"]:::external
  DI["Didit sandbox<br/>[External system]"]:::external
  PM["Postmark API, test token<br/>[External system]"]:::external
  RPC["Ethereum Hoodi public RPC<br/>[External system]"]:::external

  G -- "Pages and /v1/guest [HTTP 3100]" --> PX
  PX -- "/ to host.docker.internal:3000 [HTTP]" --> WEB
  PX -- "/v1/ to host.docker.internal:8070, sets X-Client-IP [HTTP]" --> EX
  O -- "/ops/v1 with Bearer key [HTTP 8070]" --> EX
  DV -- "Temporal UI [HTTP 8233]" --> T
  DV -- "Stub switches [HTTP 8090]" --> BS
  DV -- "up, status, down" --> SB

  BG -- "Webhook [HTTPS]" --> TUN
  TUN -- "/webhooks/bitgo/transfers [HTTP 8071]" --> CU

  EX -- "/internal/v1 [HTTP 8071]" --> CU
  EX -- "/internal/v1 [HTTP 8072]" --> VE
  EX -- "/internal/v1 [HTTP 8073]" --> LE
  EX -- "/internal/v1 [HTTP 8074]" --> CO
  EX -- "Worker, client [gRPC 7233]" --> T
  HOSTP -- "Each service: produce and consume [Kafka 9092]" --> K
  HOSTP -- "Each service: own database [JDBC 3307]" --> DB

  CU -- "Wallet calls [HTTP 3080]" --> BX
  BX -- "BitGo API [HTTPS]" --> BG
  VE -- "Binance REST [HTTP 8090]" --> BS
  BS -- "Deposit amounts by tx hash [HTTPS JSON-RPC]" --> RPC
  CO -- "Screening [HTTPS]" --> DI
  EX -- "Email notice [HTTPS]" --> PM
  SB -- "Health, each service [HTTP 9070 to 9074]" --> EX
```

| Shape / style | Meaning |
|---|---|
| Stadium, grey | Persona; here the developer also plays the Guest and the Operator |
| Outer subgraph | The environment; inner subgraphs are resources (host OS, compose project) |
| Blue | Our code: a service jar or the website, with the context components it holds |
| Amber | Platform or stand-in container we run but do not write |
| Green cylinder | Store |
| Dashed border | External system, reached over the internet |
| Arrow | Accesses: from the element that opens the connection to its target, labelled with route and `[protocol port]` |
| Arrow from the host-process box | Every service opens that connection (`DATABASE_HOST=localhost`, `KAFKA_BOOTSTRAP_SERVERS` default `localhost:9092`) |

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
