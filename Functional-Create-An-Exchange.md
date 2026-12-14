# P2 Create an Exchange

**Reader:** product and business stakeholders. **Question:** how does a Guest, with no account, get a Deposit Address and a way back to their Exchange?

Observed in the specs `exchange-creation-website`, `exchange-creation`, `creation-limits`, `creation-pause`, `address-validation`, `compliance-screening`, `deposit-address-pool`, `exchange-workflow` and `exchange-tracker`.

![P2 Create an Exchange as numbered steps in lanes: Guest, system, data, rules, other processes](img/fn_create_an_exchange.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| "If …" at the start of a card | The step or exit runs only on that branch; cards stacked in one column with "If" are alternatives |
| Purple `FROM` card | Connection point: data handed in from another process or part, at the step in its column |
| Purple `NEXT` card | Connection point: data handed on to another process or part; one without a number is a side exit on the branch it names |
| Grey `PLANNED` card | A flow decided but not built |

## Narrative

Follow the **action secret**. The Guest arrives from P1 with an Estimate, gives a Recipient Address and, if they want, a Refund Address and an email, and confirms on a review screen. The browser makes a random action secret and an idempotency key; the secret never reaches the website's server (ADR-0009, ADR-0012). exchange-service first checks the creation limits for the Guest's keyed IP hash and whether the pair is paused (an Operator's pause comes from P7). It makes a fresh Estimate within the pair's limits, has the addresses validated for their networks and screened, and only then reserves a Deposit Address from the pool. It records the Exchange with only a hash of the action secret and starts the Exchange Workflow, which arms the deposit deadline. The website shows what to send and where, and gives the private link, the status page with `#secret=` in the fragment. It keeps the Exchange and its secret in the browser for the tracker. The Exchange ID, Deposit Address and deadline go on to P3.

A Delegate would use the same Guest API and add a Minimum Receive (ADR-0006). That is decided but not built.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| Delegate | Persona | planned | [ADR-0006](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0006-delegates-are-an-additional-layer.md) |
| Give addresses and email; review | User action | observed | `exchange-creation-website` spec |
| Make the action secret and idempotency key | System action | observed | `exchange-creation-website` spec, `website/src/exchange/creation-secrets.ts` |
| Check creation limits and pause | System action | observed | `creation-limits`, `creation-pause` specs |
| Make a fresh Estimate, validate and screen the addresses | System action | observed | `exchange-creation` spec, requirement "Creation checks the request before it takes a Deposit Address" |
| Reserve a Deposit Address | System action | observed | `deposit-address-pool` spec |
| Record the Exchange and start its Workflow | System action | observed | `exchange-creation`, `exchange-workflow` specs |
| Show instructions and private link; keep in browser | System action | observed | `exchange-creation-website`, `exchange-tracker` specs |
| Private link | Data element | observed | `website/src/exchange/private-link.ts` |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
