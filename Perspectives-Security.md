# Security perspective

**Review question:** how are Guest funds, credentials and personal data protected, who can reach what, and how is misuse traced?

**Scope:** the website, the five services, the ingress, the private network and the vendors, in the production target and the local sandbox. crypto-swap v1 is **not deployed and not audited** (README). Every finding about the edge or the network is therefore about a design, not a running system.

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14. The legend for the Source column is in [README.md](Perspectives#how-to-read-a-review).

## Sub-questions

| ID | Sub-question | Requirements | Verdict |
|---|---|---|---|
| SEC-1 | Does only the intended traffic reach each part, both in the application and at the edge? | R1, R2, R3, R13, R15 | unverified |
| SEC-2 | Are Guest secrets, operator keys and vendor credentials stored, compared and supplied safely? | R4, R5, R6, R7, R8, R9, R10, R16 | missed |
| SEC-3 | Is personal data kept out of logs and kept no longer than needed? | R7, R11, R14 | unverified |
| SEC-4 | Is every operator action and every money-moving decision traced to who or what made it? | R12 | missed |

## Views used

| View | File | Why |
|---|---|---|
| Deployment L3, production target | [l3-production-target.md](Deployment-L3-Production-Target) | The trust boundaries the ADRs require |
| Deployment L3, local sandbox | [l3-local.md](Deployment-L3-Local) | Where the sandbox edge differs from the target |
| Context L2 and L3 | [l2-containers.md](Context-L2-Containers), [component-map.md](Context-Component-Map) | Which component admits which route (E3, E6, E7, C2, C4) |
| Information | [exchange-service.md](Information-Exchange-Service) | Which tables hold personal data and hashes |
| Operational | [uc-02](UC-02-Create-An-Exchange), [uc-04](UC-04-Receive-A-Deposit), [uc-16](UC-16-Operator-Views-An-Exchange) | Where a secret or a key is checked in a flow |

## Trust boundaries

This drawing overlays the production target. It adds no element the deployment view lacks; it groups them by how far each is trusted.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  subgraph ZINET["Internet [Trust zone: untrusted]"]
    G(["Guest<br/>[Persona]<br/>Browser keeps the action secret"]):::person
    BGW["BitGo webhook sender<br/>[External system]<br/>HMAC signed, used only as a hint"]:::external
  end

  subgraph ZEDGE["Edge [Trust zone: ingress, product UNDECIDED]"]
    ING["Ingress<br/>[Container: platform]<br/>TLS, one origin, strips and sets X-Client-IP"]:::infra
  end

  subgraph ZOPS["Operator access [Trust zone: VPN or bastion, UNDECIDED]"]
    O(["Operator<br/>[Persona]<br/>Bearer key, only its SHA-256 is stored"]):::person
  end

  subgraph ZPRIV["Private network [Trust zone: admitted by the network alone, ADR-0017]"]
    WEB["website<br/>[Container: Next.js]"]:::container
    EX["exchange-service<br/>[Container: Spring Boot]<br/>Guest, ops and internal routes"]:::container
    CU["custody-service<br/>[Container: Spring Boot]<br/>Webhook and internal routes"]:::container
    OTH["venue-, ledger-, compliance-service<br/>[Container: Spring Boot]<br/>Internal routes only"]:::container
    BX["BitGo Express<br/>[Container: vendor proxy, placement UNDECIDED]<br/>Holds wallet passphrases"]:::infra
    DATA[("MySQL and Kafka<br/>[Store]<br/>One database per service")]:::store
  end

  subgraph ZVEND["Vendors and SaaS [Trust zone: outbound HTTPS only]"]
    BG["BitGo<br/>[External system]<br/>Holds the keys, ADR-0004"]:::external
    BN["Binance<br/>[External system]"]:::external
    DI["Didit<br/>[External system]"]:::external
    PM["Postmark<br/>[External system]<br/>Receives the Guest email"]:::external
    TC["Temporal Cloud<br/>[External system]<br/>No client credential configured"]:::external
  end

  G -- "Pages and /v1/guest/** [HTTPS]" --> ING
  BGW -- "/webhooks/bitgo/** [HTTPS]" --> ING
  ING -- "Every other path [HTTP]" --> WEB
  ING -- "/v1/guest/** with X-Client-IP [HTTP]" --> EX
  ING -- "/webhooks/{vendor}/** [HTTP]" --> CU
  O -- "/ops/v1/** with Bearer key [HTTP]" --> EX
  EX -- "/internal/v1/** with no credential [HTTP]" --> CU
  EX -- "/internal/v1/** with no credential [HTTP]" --> OTH
  EX -- "Own database and topics [JDBC, Kafka]" --> DATA
  CU -- "Own database and topics [JDBC, Kafka]" --> DATA
  OTH -- "Own databases and topics [JDBC, Kafka]" --> DATA
  CU -- "Wallet calls [HTTP]" --> BX
  BX -- "Signed sends [HTTPS]" --> BG
  OTH -- "Venue Orders, withdrawals [HTTPS]" --> BN
  OTH -- "Screening [HTTPS]" --> DI
  EX -- "Email notice [HTTPS]" --> PM
  EX -- "Worker and client [gRPC]" --> TC
```

| Shape / style | Meaning |
|---|---|
| Subgraph | A trust zone. A connection that crosses a subgraph edge crosses a trust boundary |
| Stadium, grey | Persona |
| Blue | Our code |
| Amber | Platform or vendor proxy we would run |
| Green cylinder | Stores |
| Dashed border | External system |
| Arrow | From the element that opens the connection, labelled with the route and the protocol |
| `UNDECIDED` | The ADRs require the zone; no product is chosen |

## Requirements

| ID | Requirement | Supplied by |
|---|---|---|
| R1 | Only `/v1/guest/**` and `/webhooks/{vendor}/**` are public; every other route is deny-by-default; a test pins the list | [ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md) |
| R2 | The ingress forwards only the two public route sets; no service port is reachable from outside the private network; a deployment that cannot promise this must not run v1 | [ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md) |
| R3 | The actuator answers only on the management port, which the ingress never routes | [ADR-0018](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0018-actuator-on-a-management-port.md) |
| R4 | Ops routes need a key whose SHA-256 is in `OPS_OPERATORS`, compared in constant time; reached only from the private network; keys never logged | [ADR-0025](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0025-operators-are-admitted-by-a-key-from-configuration.md), spec `ops-console-access` |
| R5 | Only a hash of the action secret and of each action token is stored; operators never see it; an action token expires after its lifetime | [ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), spec `action-tokens` |
| R6 | The webhook is accepted only with a valid HMAC, compared in constant time, and is only a hint | ADR-0012, spec `deposit-notification` |
| R7 | The ingress strips and sets `X-Client-IP`; only an HMAC of the address is stored, and cleared once the Exchange is funded or expires | [ADR-0027](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0027-creation-limits-key-on-a-keyed-hash-of-an-ingress-set-ip.md), spec `creation-limits` |
| R8 | Secrets come from environment variables; how they are supplied is not decided | [ADR-0015](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0015-no-aws-services-or-oauth2-in-v1.md) |
| R9 | Production uses Temporal Cloud | [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md) |
| R10 | The custody vendor holds the keys; all custody access goes through our Wallet interface | [ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md) |
| R11 | Logs carry identifiers, never personal data, credentials or full payloads; no log line carries an email or an action token | Coding Standards rev 153 (copy 2026-12-02), spec `exchange-notices` |
| R12 | Every operator action records the operator, action, subject and time in the transaction of its change | ADR-0025, [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md) |
| R13 | No CORS; the action secret is sent only to the origin that served the page | [ADR-0023](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0023-website-and-guest-api-share-one-origin.md) |
| R14 | How long personal data (email, addresses) is kept | none stated. The privacy page is a placeholder (`website/src/app/privacy/page.tsx` renders `LegalPlaceholder`) |
| R15 | Browser security headers (CSP, HSTS, framing) on the website | none stated |
| R16 | Images that handle signing are pinned | none stated |

## Annotations

| View | Element or relationship | Characteristic | Source, date | Requirement | Verdict |
|---|---|---|---|---|---|
| [component-map](Context-Component-Map) | E1 Guest API, E2 Ops Console API, E3 Operator Key Filter | Route admission pinned by `RouteAdmissionIntegrationTest` (exchange, ledger, compliance), `SecurityConfigIntegrationTest` (custody), `InternalRoutesIntegrationTest` (venue) | Test sources; 2026-12-14; CI and workstation | R1 | met |
| [l3-production-target](Deployment-L3-Production-Target) | Ingress to services | Ingress product, rules and TLS not chosen; no ingress config in the repository | Deployment open questions 1, 2; 2026-12-14; target | R2 | unverified |
| [l3-local](Deployment-L3-Local) | nginx `proxy` to exchange-service | Forwards `/v1/`, wider than `/v1/guest/**`; webhooks bypass nginx through a tunnel straight to 8071 | `local/proxy/nginx.conf`, l3-local narrative; 2026-12-14; sandbox | R2 (sandbox only) | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | Management port 8081 | Actuator refused on the application port; a management-port or service-health test in each of the five services | Test sources; 2026-12-14; CI | R3 | met |
| [l3-production-target](Deployment-L3-Production-Target) | Scraper to 8081 | Who may reach 8081 in production is open | Deployment open question 3; 2026-12-14; target | R3 | unverified |
| [component-map](Context-Component-Map) | E3 Operator Key Filter | SHA-256 of the key, `MessageDigest.isEqual` | `OperatorKeys.java`; 2026-12-14; code | R4 | met |
| [l3-production-target](Deployment-L3-Production-Target) | Operator to VPN or bastion | VPN or bastion not chosen; revocation needs a redeploy | ADR-0025, deployment open question 3; 2026-12-14; target | R4 | unverified |
| [component-map](Context-Component-Map) | E7 Action Tokens | SHA-256 hex, constant-time compare; token lifetime `ACTION_TOKEN_LIFETIME` P7D | `ActionSecretHash.java`, exchange `application.yml`; 2026-12-14; code default | R5 | met |
| [information/exchange-service](Information-Exchange-Service) | `exchange_search_view` | Leaves out the action secret hash, the email and the idempotency key | Information view; 2026-12-14; code | R5 | met |
| [component-map](Context-Component-Map) | C2 BitGo Webhook Receiver, C4 Deposit Tracker | HMAC-SHA256 over the raw body, `MessageDigest.isEqual`; the transfer is fetched from BitGo | `BitGoWebhookReader.java`; 2026-12-14; code | R6 | met |
| [component-map](Context-Component-Map) | E6 Creation Guard | HMAC-SHA256 IP key; `CREATION_IP_KEY_SECRET` has no default | `IpKeyHasher.java`, exchange `application.yml`; 2026-12-14; code | R7 | met |
| [l3-production-target](Deployment-L3-Production-Target) | Ingress sets `X-Client-IP` | Only the sandbox nginx does it today | `local/proxy/nginx.conf`; 2026-12-14; sandbox | R7 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | Environment variables of every service | BitGo token and passphrases, Binance key, Didit key, Postmark token, `OPS_OPERATORS`, `CREATION_IP_KEY_SECRET`: what fills them, and how they rotate, is open | Deployment open questions 5, 7; 2026-12-14; target | R8 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | exchange-service to Temporal Cloud | `TemporalConfiguration` sets target and namespace only: no mTLS certificate, no API key | `TemporalConfiguration.java`; 2026-12-14; code | R9 | missed |
| [l3-production-target](Deployment-L3-Production-Target) | BitGo Express | Holds wallet passphrases inside the network that admits `/internal/v1/**` with no credential; placement open | Deployment open question 6, ADR-0017; 2026-12-14; target | R2, R10 | unverified |
| [l3-custody-service](Context-L3-Custody-Service) | C6 BitGo Wallet Adapter behind `Wallet` | Port `custody/domain/wallet/Wallet.java`; keys at BitGo | Code; 2026-12-14; code | R10 | met |
| [information/exchange-service](Information-Exchange-Service) | `exchange.email`, `recipient_address`, `refund_address` | Kept with the Exchange; no deletion job or retention rule found | Information view; 2026-12-14; code | R14 | unverified |
| [information/exchange-service](Information-Exchange-Service) | `exchange.creation_ip_key` | HMAC only; cleared at funding or expiry | Spec `creation-limits`; 2026-12-14; code | R7 | met |
| [l3-production-target](Deployment-L3-Production-Target) | Workflow history in Temporal Cloud | No payload codec configured, so Workflow inputs and results leave in clear JSON. Whether they carry addresses or emails | `??` | R14 | unverified |
| [component-map](Context-Component-Map) | E13 Notifier, E14 Postmark Adapter | Link tracking `None` so the token never passes Postmark's click tracker | ADR-0028; 2026-12-14; code | R11, R5 | met |
| [l3-website](Context-L3-Website) | W1 to W4 pages | No CSP, HSTS or framing header in `next.config.ts` or the sandbox nginx | Code search; 2026-12-14; code | R15 | unverified |
| [component-map](Context-Component-Map) | E17 Operator Audit Trail | Written in the transaction of the change; a failed record rolls the change back | ADR-0026 test; 2026-12-14; code | R12 | met |
| [component-map](Context-Component-Map) | E16 Write-offs | Only an operator's approval posts to `LOSSES`, recorded in the audit trail | ADR-0031; 2026-12-14; code | R12 | met |
| [uc-17](UC-17-Review-A-Held-Exchange) | E2 to O4, link a KYC document | The link is made in compliance-service and the audit record is written only once its answer returns, so a crash between them leaves a change with no record | Root README, Operator recovery; 2026-12-14; code | R12 | missed |
| [l3-local](Deployment-L3-Local) | Sandbox image `bitgo/express:latest` | Not pinned; the proxy that signs sends could change under the same tag | `local/compose.yaml`; 2026-12-14; sandbox | R16 | unverified |

## Conclusions

**SEC-1, routes: unverified.** The application half is met: every service pins its public, internal and ops routes in a test, and the actuator is refused on the application port. The edge half rests on an ingress and a private network that do not exist yet. ADR-0017 says a deployment that cannot promise them must not run v1.
- Follow-up (gap): choose the ingress and the network enforcement, then add a deployment smoke test that calls `/ops/v1`, `/internal/v1` and `:8081` from outside and expects no answer.
- Follow-up (view change): the sandbox should route `/webhooks/bitgo/**` through nginx and forward only `/v1/guest/`, as [l3-local.md](Deployment-L3-Local) asks.

**SEC-2, secrets and keys: missed.** Hashing and constant-time compares are done right for the action secret, action tokens, operator keys, the IP key and the webhook. But ADR-0005 puts production on Temporal Cloud, and the code has no way to authenticate to it. Secret supply and rotation are open, and BitGo Express, which holds wallet passphrases, would sit inside a network that admits internal routes with no credential.
- Follow-up (gap): add mTLS or API-key settings to `TemporalConfiguration`, with the credential from the environment.
- Follow-up (ADR proposal): decide how secrets are supplied and rotated, and where BitGo Express runs and who may reach it.

**SEC-3, personal data: unverified.** Logging rules exist and specs pin them for emails, tokens and operator keys. No retention period is stated for emails and addresses, the privacy page is a placeholder, and no one has checked what Workflow history sends to Temporal Cloud.
- Follow-up (gap): the owner states a retention period per personal field, which needs a jurisdiction first (see [location.md](Perspectives-Location)).
- Follow-up (gap): list what each Workflow input and result carries; decide whether a payload codec is needed before Temporal Cloud.
- Follow-up (gap): ask the owner whether the website needs CSP and HSTS headers, and which ones.

**SEC-4, tracing misuse: missed.** Every operator action inside exchange-service, including Write-off approvals, is recorded with the operator's name in the transaction of its change. A forged webhook cannot record a deposit, and abuse of creation can be traced by hashing a suspect address under the same key. The exception is linking a KYC document: the change happens in compliance-service first, and the record follows. ADR-0026 does not cover that case.
- Follow-up (ADR proposal): refine ADR-0026 for an operator action whose change is in another service, for example by recording the intent before the call and its outcome after.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
