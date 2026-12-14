# Location perspective

**Review question:** where do the services run, where are the Guests, and where does each kind of Guest data go?

**Scope:** production hosting, Temporal Cloud and the four vendors, and every store or vendor that receives personal data: email, Recipient and Refund Addresses, the IP key and compliance records. crypto-swap v1 is **not deployed**. The only places it runs today are a developer laptop and GitHub-hosted CI runners, and neither holds real Guest data.

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14. Legend in [README.md](Perspectives#how-to-read-a-review).

## Sub-questions

| ID | Sub-question | Requirements | Verdict |
|---|---|---|---|
| LO-1 | In which jurisdiction and region does production run, and which Guests may it serve? | R1, R2, R3 | unverified |
| LO-2 | Where does each kind of Guest data go, and does a stated basis cover each transfer? | R4, R6, R7, R8 | unverified |
| LO-3 | Can every vendor and Temporal Cloud be reached from that region, through addresses vendors can allow-list? | R5, R9 | unverified |

## Views used

| View | File | Why |
|---|---|---|
| Deployment L1 to L3 | [README.md](Deployment), [l3-production-target.md](Deployment-L3-Production-Target), [l3-local.md](Deployment-L3-Local) | Providers and their places |
| Information | [README.md](Information), [exchange-service.md](Information-Exchange-Service), [compliance-service.md](Information-Compliance-Service) | Which table holds which personal data |
| Context L1 | [l1-system-context.md](Context-L1-System-Context) | Which external system receives what |

## Requirements

| ID | Requirement | Supplied by |
|---|---|---|
| R1 | The jurisdiction we operate from; the custody vendor is chosen by who will onboard us there | [ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md): "not yet decided" |
| R2 | How long unclaimed funds are held, and what happens to them | ADR-0004: depends on the jurisdiction, "not yet decided" |
| R3 | Hosting region and data residency | none stated |
| R4 | The Guest's email leaves for Postmark, covered by the notice ADR-0007 gives at creation | [ADR-0028](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0028-email-notices-go-through-postmarks-http-api.md), [ADR-0007](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0007-reaching-guests-without-accounts.md) |
| R5 | No AWS service in v1; production uses Temporal Cloud | [ADR-0015](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0015-no-aws-services-or-oauth2-in-v1.md), [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md) |
| R6 | A privacy policy that tells Guests where their data goes | none stated. The page exists but renders `LegalPlaceholder` |
| R7 | Only a keyed hash of the Guest's IP address is stored | [ADR-0027](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0027-creation-limits-key-on-a-keyed-hash-of-an-ingress-set-ip.md) |
| R8 | CI holds no secrets and reaches no vendor | `docs/agents/harness.md` Guardrails |
| R9 | Fixed egress addresses for vendor allow-lists | none stated |

## Annotations

| View | Element or relationship | Characteristic | Source, date | Requirement | Verdict |
|---|---|---|---|---|---|
| [deployment](Deployment) | Production hosting | Provider and region undecided | Deployment open question 1; 2026-12-14; target | R1, R3 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | Temporal Cloud namespace | Region and retention undecided; Workflow history leaves our network | Deployment open question 4; 2026-12-14; target | R3 | unverified |
| [information/exchange-service](Information-Exchange-Service) | `exchange.email`, E14 to Postmark | Email sent to Postmark for each notice, covered by the notice at creation. Postmark's data location is `??` | ADR-0028; 2026-12-14; code | R4 | met |
| [information/compliance-service](Information-Compliance-Service) | O5 to Didit | Recipient and Refund Addresses and deposits screened at Didit; KYC document references kept in `kyc_document`. Didit's data location is `??` | Information view; 2026-12-14; code | R6 | unverified |
| [l1-system-context](Context-L1-System-Context) | C6 to BitGo, V5 to Binance | Recipient and Refund Addresses go to BitGo for refunds and to Binance for payouts. The vendors' data locations are `??` | Context view; 2026-12-14; code | R6 | unverified |
| [information/exchange-service](Information-Exchange-Service) | `exchange.creation_ip_key` | A keyed hash, not the address, so no IP address is stored | `IpKeyHasher.java`; 2026-12-14; code | R7 | met |
| [l3-ci](Deployment-L3-CI) | CI runners | GitHub-hosted `ubuntu-latest`; `permissions: contents: read`, no secrets; WireMock for every vendor, so no Guest data | `check.yml`; 2026-12-14; CI | R8 | met |
| [l3-production-target](Deployment-L3-Production-Target) | Outbound to vendors and Temporal Cloud | Fixed egress addresses for vendor allow-lists undecided | Deployment open question 10; 2026-12-14; target | R9 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | Guests | Where Guests may come from, and any country block at the ingress | `??` | R1 | unverified |

## Conclusions

**LO-1, jurisdiction and region: unverified.** ADR-0004 makes the jurisdiction the deciding input for the custody vendor and for how long unclaimed funds are held, and it is not chosen. No hosting region is chosen either.
- Follow-up (gap): the owner chooses the jurisdiction. Then an ADR records the hosting region, the Temporal Cloud region and the Guest countries served.

**LO-2, where Guest data goes: unverified.** The email to Postmark is covered by ADR-0007's notice. The addresses and screening data sent to Didit, BitGo and Binance, and the Workflow data in Temporal Cloud, have no stated basis, and the privacy policy is a placeholder.
- Follow-up (view change): add a data-location table to the information view: each personal field, the stores and vendors that receive it, and their region.
- Follow-up (gap): the owner writes the privacy policy once LO-1 is decided.

**LO-3, reaching vendors from the region: unverified.** Whether vendors need fixed source addresses to allow-list and whether Temporal Cloud offers the chosen region are both open.
- Follow-up (gap): ask each vendor whether it needs an IP allow-list, and plan fixed egress if so.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
