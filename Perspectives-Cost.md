# Cost perspective

**Review question:** what would running and maintaining crypto-swap cost, and which assumptions drive that cost?

**Scope:** the cost each Exchange causes (vendor calls, on-chain fees), the fixed cost of the production topology, and the cost of building and checking changes. crypto-swap v1 is **not deployed**, so no bill exists. This review records no price: every price is `??` until the owner or a vendor price list supplies it.

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14. Legend in [README.md](Perspectives#how-to-read-a-review).

## Sub-questions

| ID | Sub-question | Requirements | Verdict |
|---|---|---|---|
| CO-1 | Is there a budget, and a Margin, that the cost must fit? | R1, R2 | unverified |
| CO-2 | What does each Exchange cost in vendor calls and on-chain fees, and who bears each? | R3, R4, R7 | unverified |
| CO-3 | What fixed cost does the production topology carry? | R5, R6 | unverified |
| CO-4 | What does building and checking changes cost? | R8 | unverified |

## Views used

| View | File | Why |
|---|---|---|
| Context L1 | [l1-system-context.md](Context-L1-System-Context) | The vendors that charge per use |
| Deployment L1 and L3 | [README.md](Deployment), [l3-production-target.md](Deployment-L3-Production-Target), [l3-ci.md](Deployment-L3-CI) | What would run, and what CI uses |
| Operational | [README.md](Operational) | How many vendor calls each use case makes |
| Information | [compliance-service.md](Information-Compliance-Service) | How many screenings an Exchange takes |

## Requirements

| ID | Requirement | Supplied by |
|---|---|---|
| R1 | A running budget per month, or a cost ceiling per Exchange | none stated |
| R2 | The Margin is our earnings, built into the Estimate's rate together with the network and Venue fees we pay | [CONTEXT.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/CONTEXT.md). Its value is "not decided": `ESTIMATE_MARGIN` has no default |
| R3 | No working capital on the Venue; accept a second on-chain hop per Exchange | [ADR-0002](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0002-transfer-deposit-to-venue-per-exchange.md) |
| R4 | Accept the custody vendor's per-transaction cost rather than own key management | [ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md) |
| R5 | Rather run v1 without a cloud account than carry one for secrets alone | [ADR-0015](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0015-no-aws-services-or-oauth2-in-v1.md) |
| R6 | Five services plus the website, split only at vendor or audit boundaries | [ADR-0008](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0008-monorepo-of-five-hexagonal-services.md) |
| R7 | A refund for BTC and ETH is sent less the network-fee estimate; no Margin is taken | [ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md), README |
| R8 | A limit on CI minutes or agent usage | none stated |

## Annotations

| View | Element or relationship | Characteristic | Source, date | Requirement | Verdict |
|---|---|---|---|---|---|
| [l1-system-context](Context-L1-System-Context) | Estimator E4, Margin | `ESTIMATE_MARGIN` has no default: its value is not decided | exchange `application.yml`; 2026-12-14; code | R2 | unverified |
| [uc-07](UC-07-Sweep-To-The-Venue) | C5 sweep to Binance | One on-chain send per Exchange. Whether its network fee is in the Venue terms' network fee is `??`; BitGo's price per send is `??` | ADR-0002; 2026-12-14; code | R3, R4 | unverified |
| [uc-08](UC-08-Convert-On-The-Venue) | V3 Venue Orders | Up to 5 Venue Orders per Exchange by default. The Venue fee is in the Venue terms the Estimate builds into the rate; Binance's fee rate is `??` | README, [get-an-estimate](Functional-Get-An-Estimate); 2026-12-14; code default | R4 | unverified |
| [uc-09](UC-09-Pay-Out) | V4 withdrawal | One withdrawal per Exchange; its network fee is posted to the Ledger with the payout. Binance's withdrawal fee is `??` | README; 2026-12-14; code | R4 | unverified |
| [information/compliance-service](Information-Compliance-Service) | O5 Didit Adapter | At least two screenings per Exchange (the Recipient Address at creation and the deposit), more for a Refund Address and before each refund. Didit's price per screening is `??` | Information view; 2026-12-14; code | R4 | unverified |
| [uc-12](UC-12-Notify-The-Guest) | E14 Postmark Adapter | Up to one email per notice kind per Exchange, for Guests who gave an email; a send with unknown outcome may repeat (ADR-0028). Postmark's price is `??` | Spec `exchange-notices`; 2026-12-14; code | R4 | unverified |
| [uc-10](UC-10-Refund-A-Deposit) | Refund, holding-wallet move | Network fees deducted from the amount returned; a deposit smaller than the fees leaves nothing | ADR-0004; 2026-12-14; code | R7 | met |
| [deposit-address-pool](Concurrency-Deposit-Address-Pool) | C3 Deposit Address pool | 100 addresses per Asset by default. BitGo's charge per address or per wallet is `??` | custody `application.yml`; 2026-12-14; code default | R4 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | Runtime topology | 5 services and the website; MySQL; Kafka; BitGo Express; ingress; VPN or bastion; scraper. Instance counts and provider prices are `??` | Deployment view; 2026-12-14; target | R6 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | Temporal Cloud namespace | Its price and the actions each Exchange uses | `??` | R6 | unverified |
| [deployment](Deployment) | No AWS account | No cloud secrets store; secrets source open | ADR-0015, deployment open question 5; 2026-12-14; target | R5 | met |
| [l3-ci](Deployment-L3-CI) | CI `check.yml` | One `ubuntu-latest` run per push to `main`, at most 30 minutes. Minutes used per month are `??` | `check.yml`; 2026-12-14; CI | R8 | unverified |
| [development](Development) | Coding and review agents | Each issue runs one coding agent and two review agents. Usage per issue is `??` | Development view; 2026-12-14; workstation | R8 | unverified |

## Conclusions

**CO-1, budget and Margin: unverified.** No budget is stated, and the Margin, our earnings on each Exchange, is still undecided. Until both exist, no cost can be judged too high.
- Follow-up (gap): the owner states a monthly budget and the Margin, or a target cost per Exchange.

**CO-2, cost per Exchange: unverified.** The architecture fixes how many paid calls an Exchange makes: one sweep, up to five Venue Orders, one withdrawal, at least two screenings, and a few emails. The Venue fee and a network fee come in the Venue terms and are built into the Guest's rate beside the Margin; refund fees are deducted from the refund. Who bears the sweep's network fee, and the vendor fees for screening, email and custody, is not written down. No vendor price is on record.
- Follow-up (gap): state which fees are built into the rate and which we absorb.
- Follow-up (gap): collect vendor prices for BitGo (per send and per address), Binance (trading and withdrawal), Didit (per screening) and Postmark (per email). Then add a cost-per-Exchange table to this review.

**CO-3, fixed cost: unverified.** ADR-0008 chose five services over one deployable for isolation, and that sets the number of processes to run. ADR-0015 avoids a cloud account. With no provider chosen, nothing can be priced.
- Follow-up (gap): price the production topology once the hosting ADR is made (deployment open question 1).

**CO-4, development cost: unverified.** CI runs once per merge, and agents do most changes. Neither is measured.
- Follow-up (gap): ask the owner whether GitHub Actions minutes and agent usage need a limit, and record the current spend.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
