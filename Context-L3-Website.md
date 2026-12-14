# Level 3: website components

**Reader:** developers changing the Guest website. **Question:** which part of the website does what, and what does it exchange with the Guest, the browser and exchange-service?

The website is a Next.js 16 site (`website/src`). Its pages are served by the Next.js server, but every call to the Guest API is made by browser code, so the action secret never passes through the website's server ([ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), [ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md)). The website and the Guest API share one origin behind the ingress ([ADR-0023](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0023-website-and-guest-api-share-one-origin.md)). Its look and accessibility rules are in [ADR-0032](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0032-the-website-has-its-own-identity-and-meets-wcag-2-2-aa.md) and `DESIGN.md`.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  G(["Guest<br/>[Persona: external]<br/>Swaps one coin for another, no account"]):::person
  ING["Ingress<br/>[Container: platform, nginx locally]<br/>One origin; forwards only public routes"]:::infra
  EX["exchange-service<br/>[Container: Spring Boot]<br/>Guest API, Estimator, Exchange Workflow"]:::container
  LS[("Browser local storage<br/>[Store: Web Storage]<br/>Exchanges made in this browser, with their action secrets")]:::store

  subgraph WEB["website [Container: Next.js 16]"]
    W1["Exchange Form<br/>[Component: React page]<br/>Pair, amount, Estimate, addresses, action secret, create"]:::component
    W2["Status Page<br/>[Component: React page]<br/>Status, Deposit Address, approval and refund forms"]:::component
    W3["Tracker<br/>[Component: React page]<br/>Find an Exchange by Exchange ID or private link"]:::component
    W4["Information Pages<br/>[Component: React pages]<br/>How it works, FAQ, terms, privacy, AML/KYC, support"]:::component
    W5["Guest API Client<br/>[Component: generated TypeScript]<br/>Typed calls to /v1/guest, from the OpenAPI document"]:::component
  end

  G <-- "Page requests / pages [HTTPS]" --> ING
  ING <-- "Page requests / HTML and scripts [HTTP]" --> WEB
  W4 -- "How it works, FAQ, terms, policies, support form" --> G
  G -- "Pair, amount, addresses, email" --> W1
  W1 -- "Estimate, deposit instructions, private link" --> G
  G <-- "Refund Address, approval answer / Status, next step" --> W2
  G -- "Exchange ID or private link" --> W3
  W3 -- "Exchange ID, action secret from the fragment" --> W2
  W1 -- "Exchange and action secret" --> LS
  LS -- "Kept Exchanges and their action secrets" --> W3
  LS -- "Action secret of this Exchange" --> W2
  W1 -- "Estimate request; creation with action secret and Idempotency-Key" --> W5
  W2 -- "Exchange read; Refund Address or answer with action secret" --> W5
  W5 <-- "Requests / Assets, pairs, limits, Estimates, Exchange views [HTTPS /v1/guest, same origin]" --> ING
  ING <-- "/v1/guest/** requests / answers [HTTP]" --> EX
```

| Shape / style | Meaning |
|---|---|
| Stadium, grey | Persona |
| Rectangle, teal | Component of the website |
| Rectangle, blue | Neighbouring container we build |
| Rectangle, amber | Platform container we run but do not write |
| Cylinder, green | Store (here, the browser's own storage) |
| Box titled `website [Container]` | The container; nesting means *contains* |
| Solid arrow | Data flow, pointing the way the data moves, labelled with the data and `[transport]` when it crosses a container |
| Two-headed arrow | Both directions; the label reads `out / in` from the left-hand element |
| `[HTTPS /v1/guest, same origin]` | Browser call to the Guest API through the ingress (ADR-0023) |

## Narrative

Follow the **action secret**. The Guest fills in the Exchange Form: pair, amount, Recipient Address, optional Refund Address and email. The form asks the Guest API Client for an Estimate, then for creation; at creation the browser makes a random action secret and an `Idempotency-Key`, and the client sends both through the ingress to exchange-service's `/v1/guest/exchanges`. exchange-service keeps only the secret's hash. The form stores the Exchange and its secret in the browser's local storage and shows the private link, `/exchanges/{exchangeId}#secret=...`; browsers send no fragment to a server. Later the Guest opens the Tracker, which lists the Exchanges kept in this browser or takes a pasted Exchange ID or private link, and opens the Status Page. The Status Page reads the Exchange by its ID and, when the Exchange waits for the Guest, sends the Refund Address or the approval answer with the action secret in the request body. Every call goes through the Guest API Client, generated from exchange-service's OpenAPI document; a test refuses direct `fetch` calls elsewhere (`website/src/api/direct-fetch-lint.test.ts`). The Information Pages call nothing.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| W1 Exchange Form | Component | observed | `website/src/exchange/`, `website/src/app/page.tsx` |
| W2 Status Page | Component | observed | `website/src/exchange-status/`, `website/src/app/exchanges/[exchangeId]` |
| W3 Tracker | Component | observed | `website/src/tracker/`, `website/src/app/track` |
| W4 Information Pages | Component | observed | `website/src/site/`, `website/src/support/`, `website/src/app/*` |
| W5 Guest API Client | Component | observed | `website/src/api/guest-api.ts`, `website/src/api/generated` |
| Browser local storage | Store | observed | `website/src/exchange/exchange-store.ts` (key `crypto-swap.exchanges`) |
| Ingress | Container: platform | observed locally | `local/proxy/nginx.conf` (`/v1/` to exchange-service, `/` to the website) |
| exchange-service | Container | observed | [l3-exchange-service.md](Context-L3-Exchange-Service) |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
