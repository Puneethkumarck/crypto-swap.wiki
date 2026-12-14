# P4 Refund a deposit

**Reader:** product and business stakeholders. **Question:** how does a Guest get their deposit back when the Exchange cannot complete before the sweep?

Observed in the specs `exchange-refund`, `refund-screening`, `exchange-approval` (decline and no answer), `exchange-review` (refund decision), `unclaimed-funds` and `deposit-address-cooldown`. A return of a deposit already swept to the Venue is an Operator's order in P7 ([operate.md](Functional-Operate)).

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  CPI1{{"From P3 Execute an Exchange<br/>[Connection point]<br/>Refund reason"}}:::connect
  CPI2{{"From P7 Operate<br/>[Connection point]<br/>Refund decision, Refund Address"}}:::connect
  CPI3{{"From P6 Notify the Guest<br/>[Connection point]<br/>Action token"}}:::connect
  S1["Move the Exchange to its refund Stage<br/>[System action]"]:::auto
  C1["Outside limits or refused: shows Failed while sent. Declined or unanswered: shows Refund Pending<br/>[Constraint]"]:::constraint
  S2["Wait in Refund Pending for a Refund Address<br/>[System action]"]:::auto
  G(["Guest<br/>[Persona: external]<br/>Swaps one coin for another, no account"]):::actor
  A1["Give a Refund Address with the action secret or token<br/>[User action]"]:::manual
  D1[/"Refund Address<br/>[Data element]"/]:::data
  S3["Screen the Refund Address again<br/>[System action]"]:::auto
  D2[/"Address screening decision<br/>[Data element]"/]:::data
  S4["Read the network-fee estimate and work out the refund amount<br/>[System action]"]:::auto
  C2["BTC and ETH less the network fee, USDT and USDC whole, no Margin; no larger than the fee: nothing sent<br/>[Constraint]"]:::constraint
  C3["Holding-move delay, 7 days by default; only if worth twice the network fee; the claim never expires<br/>[Constraint]"]:::constraint
  S8["Move the deposit to the holding wallet and release the Deposit Address<br/>[System action]"]:::auto
  S5["Send the refund from custody, or from the holding wallet<br/>[System action]"]:::auto
  D3[/"Refund transfer<br/>[Data element]"/]:::data
  S6["Post the refund and its network fee; Status Refunded<br/>[System action]"]:::auto
  A2["Receive the refund in own wallet<br/>[User action]"]:::manual
  S7["Hold the Deposit Address through its cooldown, then release it<br/>[System action]"]:::auto
  CPO1{{"To P6 Notify the Guest<br/>[Connection point]<br/>Status change"}}:::connect
  CPO2{{"To P7 Operate<br/>[Connection point]<br/>Stopped refund"}}:::connect

  CPI1 --> S1
  CPI2 --> S1
  C1 -.- S1
  S1 -- "Refund Address on file" --> S3
  S1 -- "none on file" --> S2
  S2 --> CPO1
  CPI3 -.->|reference| A1
  G --> A1
  S2 -- "before the move" --> A1
  C3 -.- S8
  S2 -- "delay passed" --> S8
  S8 -- "address given after the move, held for an operator" --> CPO2
  A1 --> D1
  D1 --> S3
  S3 --> D2
  D2 -- "proceed" --> S4
  D2 -- "hold or refuse" --> CPO2
  CPI2 -- "another Refund Address, retry" --> S3
  C2 -.- S4
  S4 --> S5
  S5 --> D3
  D3 --> S6
  D3 --> A2
  S6 --> CPO1
  S6 --> S7
  S5 -- "failed or late" --> CPO2
```

| Shape / style | Meaning |
|---|---|
| Stadium, white, thick border | Persona |
| Rectangle, amber | User action (manual) |
| Rectangle, blue | System action (automatic) |
| Parallelogram, green | Data element |
| Rectangle, red, dashed border | Constraint |
| Hexagon, purple | Connection point: data handed to or from another process |
| Solid arrow | Process flow; a label names the branch taken |
| Dotted arrow `reference` | Reference data read when the step runs |
| Dotted line, no head | Constraint attached to a step |

## Narrative

Follow the **Refund Address**. A refund starts from P3 (amount outside the limits, a declined or unanswered Estimate, a screening refusal) or from an Operator's refund decision on a held review (P7). If the Guest gave a Refund Address at creation, it is screened again now. If not, the Exchange waits in Refund Pending, and a Guest with an email gets a notice with an action token (P6). The Guest gives the address on the status page with the action secret or that token. An address that screening does not clear stops the refund for an Operator, who retries or gives another address (P7). Once it clears, the refund amount is worked out from the network-fee estimate: BTC and ETH less the fee, USDT and USDC whole, and never any Margin. custody-service sends it, and the refund and its network fee are posted. The Exchange is Refunded, the Status change goes to P6, and the Deposit Address enters its cooldown.

If no Refund Address comes within the holding-move delay (7 days by default), the deposit is moved to the single holding wallet, less the move's fee, so its Deposit Address can go back to the pool; one worth less than twice the network fee is not moved and nothing is refunded. The Guest's claim never expires. An address the Guest gives after the move is held for an Operator, who releases or refuses it (P7); once released and screened, the refund is sent from the holding wallet.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| Move to the refund Stage | System action | observed | `exchange-refund`, `exchange-approval` specs |
| Wait in Refund Pending | System action | observed | `exchange-refund` spec, "An Exchange with no Refund Address waits in Refund Pending" |
| Give a Refund Address | User action | observed | `exchange-refund` spec, "The Guest gives a Refund Address with the action secret" |
| Screen the Refund Address again | System action | observed | `refund-screening` spec |
| Move the deposit to the holding wallet | System action | observed | `unclaimed-funds` spec; `infrastructure/workflow/HoldingActivities*` run by the Exchange Workflow |
| Read the network-fee estimate | System action | observed | `exchange-refund` spec, `custody-transfers` spec |
| Send the refund | System action | observed | `exchange-refund`, `custody-transfers` specs |
| Post the refund | System action | observed | `exchange-refund` spec, "The refund and its network fee are recorded in the Ledger, with no Margin" |
| Refund transfer | Data element | observed | `exchange-refund` spec |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
