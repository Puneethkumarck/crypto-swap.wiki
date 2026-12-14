# P1 Get an Estimate

**Reader:** product and business stakeholders. **Question:** how does a Guest learn what they will probably receive?

Observed in the specs `guest-estimate`, `exchange-form` and `venue-quote`, and in `website/src/exchange/ExchangeForm.tsx`.

![P1 Get an Estimate as numbered steps in four lanes: Guest, system, data, rules](img/fn_get_an_estimate.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |

## Narrative

Follow the **Estimate**. The Guest opens the exchange form and the system lists the Assets and pairs it supports (BTC on Bitcoin; ETH, USDT and USDC on Ethereum). The Guest picks a pair and types an amount, on the send side or the receive side. The system asks the Venue for its terms on that pair: current price, limits, Venue fee and network fee. It builds the Estimate by putting our Margin into the rate, so the Guest sees one rate and no separate fee. If the amount is outside the pair's minimum or maximum, the Guest sees the limits instead. The Guest reads the Estimate and moves on to P2 with it.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| Guest | Persona | observed | CONTEXT.md |
| Open the exchange form | User action | observed | `exchange-form` spec, `website/src/app/page.tsx` |
| List supported Assets and pairs | System action | observed | `guest-estimate` spec (`/v1/guest/assets`, `/v1/guest/pairs`) |
| Pick a pair and enter an amount | User action | observed | `exchange-form` spec |
| Get Venue terms for the pair | System action | observed | `venue-quote` spec |
| Build the Estimate | System action | observed | `guest-estimate` spec, `domain/estimate/Estimator.java` |
| Margin | Data element | observed | CONTEXT.md, `EstimateProperties` |
| Estimate with minimum and maximum | Data element | observed | `guest-estimate` spec (`/v1/guest/estimates`, `/v1/guest/limits`) |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
