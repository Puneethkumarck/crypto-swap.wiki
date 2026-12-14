# P1 Get an Estimate

**Reader:** product and business stakeholders. **Question:** how does a Guest learn what they will probably receive?

Observed in the specs `guest-estimate`, `exchange-form` and `venue-quote`, and in `website/src/exchange/ExchangeForm.tsx`.

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  G(["Guest<br/>[Persona: external]<br/>Wants to swap one coin for another"]):::actor
  A1["Open the exchange form<br/>[User action]"]:::manual
  S1["List supported Assets and pairs<br/>[System action]"]:::auto
  D1[/"Assets and pairs<br/>[Data element]"/]:::data
  A2["Pick a pair and enter an amount on either side<br/>[User action]"]:::manual
  D2[/"Pair and amount<br/>[Data element]"/]:::data
  S2["Get Venue terms for the pair<br/>[System action]"]:::auto
  D3[/"Venue terms: price, limits, Venue fee, network fee<br/>[Data element]"/]:::data
  S3["Build the Estimate with the Margin in the rate<br/>[System action]"]:::auto
  D4[/"Margin<br/>[Data element: configuration]"/]:::data
  D5[/"Estimate with minimum and maximum<br/>[Data element]"/]:::data
  C1["Floating rate only: the Estimate is not a guarantee, no fee shown apart (ADR-0003)<br/>[Constraint]"]:::constraint
  C2["Amount outside the pair's minimum or maximum: no Estimate, the limits are shown<br/>[Constraint]"]:::constraint
  A3["Read the Estimate and the limits<br/>[User action]"]:::manual
  CP1{{"To P2 Create an Exchange<br/>[Connection point]<br/>Estimate"}}:::connect

  G --> A1
  A1 --> S1
  S1 --> D1
  D1 --> A2
  A2 --> D2
  D2 --> S2
  S2 --> D3
  D3 --> S3
  D4 -.->|reference| S3
  S3 --> D5
  C1 -.- S3
  C2 -.- S3
  D5 --> A3
  A3 --> CP1
```

| Shape / style | Meaning |
|---|---|
| Stadium, white, thick border | Persona |
| Rectangle, amber | User action (manual) |
| Rectangle, blue | System action (automatic) |
| Parallelogram, green | Data element |
| Rectangle, red, dashed border | Constraint |
| Hexagon, purple | Connection point: data handed to or from another process |
| Solid arrow | Process flow |
| Dotted arrow `reference` | Reference data read when the step runs |
| Dotted line, no head | Constraint attached to a step |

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
