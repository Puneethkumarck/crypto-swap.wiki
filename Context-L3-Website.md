# Level 3: website components

**Reader:** developers changing the Guest website. **Question:** which part of the website does what, and what does it exchange with the Guest, the browser and exchange-service?

The website is a Next.js 16 site (`website/src`). Its pages are served by the Next.js server, but every call to the Guest API is made by browser code, so the action secret never passes through the website's server ([ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), [ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md)). The website and the Guest API share one origin behind the ingress ([ADR-0023](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0023-website-and-guest-api-share-one-origin.md)). Its look and accessibility rules are in [ADR-0032](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0032-the-website-has-its-own-identity-and-meets-wcag-2-2-aa.md) and `DESIGN.md`.

![website components in five layers: the Guest; the pages (Information Pages, Tracker, Exchange Form, Status Page); browser local storage and the Guest API Client; the Ingress; and, behind it, the website's Next.js server and exchange-service](img/ctx_l3_website.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Box in layers 2 and 3 | A component of the website; the type line starts with its ID (W1–W5) from [component-map.md](Context-Component-Map). Green: the browser's own storage |
| Layer 5 | The website container's Next.js server, and the neighbouring container, behind the Ingress |
| `/v1/guest`, same origin | Browser call to the Guest API through the ingress ([ADR-0023](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0023-website-and-guest-api-share-one-origin.md)) |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | Guest ↔ Ingress | Out: page requests. Back: pages | HTTPS |
| 2 | Ingress ↔ website (Next.js server) | Out: page requests. Back: HTML and scripts | HTTP |
| 3 | W4 Information Pages → Guest | How it works, FAQ, terms, policies, support form | — |
| 4 | Guest → W1 Exchange Form | Pair, amount, addresses, email | — |
| 5 | W1 → Guest | Estimate, deposit instructions, private link | — |
| 6 | Guest ↔ W2 Status Page | Out: Refund Address, approval answer. Back: Status, next step | — |
| 7 | Guest → W3 Tracker | Exchange ID or private link | — |
| 8 | W3 → W2 | Exchange ID, action secret from the fragment | — |
| 9 | W1 → Browser local storage | Exchange and action secret | — |
| 10 | Browser local storage → W3 | Kept Exchanges and their action secrets | — |
| 11 | Browser local storage → W2 | Action secret of this Exchange | — |
| 12 | W1 → W5 Guest API Client | Estimate request; creation with action secret and `Idempotency-Key` | — |
| 13 | W2 → W5 | Exchange read; Refund Address or answer with action secret | — |
| 14 | W5 ↔ Ingress | Out: requests. Back: Assets, pairs, limits, Estimates, Exchange views | HTTPS `/v1/guest`, same origin |
| 15 | Ingress ↔ exchange-service | Out: `/v1/guest/**` requests. Back: answers | HTTP |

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
