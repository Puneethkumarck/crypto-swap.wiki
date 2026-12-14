# P3 Execute an Exchange

**Reader:** product and business stakeholders. **Question:** what happens between the Guest's deposit and the payout, and where can it stop?

The process is drawn in two parts so each stays readable: **A**, from the deposit to the decision to sweep; **B**, from the sweep to the payout. Part A hands over to part B through the connection point "Deposit cleared for the sweep".

Observed in the specs `transfer-webhook-registration`, `deposit-notification`, `exchange-deposit`, `deposit-drop`, `ledger-postings`, `exchange-deposit-screening`, `deposit-screening`, `exchange-refund` (limits check), `exchange-approval`, `exchange-sweep`, `venue-funding-address`, `custody-transfers`, `venue-deposit-credit`, `exchange-conversion`, `venue-orders`, `exchange-payout`, `venue-withdrawals`, `deposit-address-cooldown`, `exchange-status-page` and `exchange-tracker`.

## Part A: deposit, screen, re-check

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  CPI1{{"From P2 Create an Exchange<br/>[Connection point]<br/>Exchange ID, Deposit Address, deadline"}}:::connect
  CPI2{{"From P5 Irregular deposits<br/>[Connection point]<br/>Late deposit"}}:::connect
  G(["Guest<br/>[Persona: external]<br/>Has the Deposit Address"]):::actor
  A1["Send coins from own wallet to the Deposit Address<br/>[User action]"]:::manual
  S1["Learn of the transfer from the custody vendor and match it to an Exchange<br/>[System action]"]:::auto
  D1[/"Deposit notification<br/>[Data element]"/]:::data
  S2["Record the deposit and wait for confirmations<br/>[System action]"]:::auto
  C1["Confirmations per Asset; a dropped deposit returns the Exchange to Waiting<br/>[Constraint]"]:::constraint
  S3["Post the deposit as owed to the Guest<br/>[System action]"]:::auto
  S4["Screen the deposit<br/>[System action]"]:::auto
  D2[/"Screening decision: proceed, hold or refuse<br/>[Data element]"/]:::data
  S5["Check the amount against fresh limits; compare a fresh Estimate with the original<br/>[System action]"]:::auto
  C2["Drift over the threshold, 2% by default, against the Guest: Awaiting Approval for 24 hours<br/>[Constraint]"]:::constraint
  A2["Approve or decline the new Estimate with the action secret or token<br/>[User action]"]:::manual
  CPI3{{"From P6 Notify the Guest<br/>[Connection point]<br/>Action token"}}:::connect
  CPI4{{"From P7 Operate<br/>[Connection point]<br/>Release decision, retry order"}}:::connect
  CPO1{{"To P5 Irregular deposits<br/>[Connection point]<br/>Deposit not taken by the Exchange"}}:::connect
  CPO2{{"To P4 Refund a deposit<br/>[Connection point]<br/>Refund reason"}}:::connect
  CPO3{{"To P7 Operate<br/>[Connection point]<br/>Held review, stopped step"}}:::connect
  CPB{{"To part B<br/>[Connection point]<br/>Deposit cleared for the sweep"}}:::connect

  CPI1 --> G
  G --> A1
  A1 --> S1
  S1 --> D1
  S1 -- "another Asset, second transfer, no Exchange" --> CPO1
  CPI2 --> S2
  D1 --> S2
  C1 -.- S2
  S2 --> S3
  S3 --> S4
  S4 --> D2
  D2 -- "proceed" --> S5
  D2 -- "hold" --> CPO3
  D2 -- "refuse" --> CPO2
  C2 -.- S5
  S5 -- "outside limits" --> CPO2
  S5 -- "drifted" --> A2
  CPI3 -.->|reference| A2
  A2 -- "decline or no answer" --> CPO2
  A2 -- "approve" --> CPB
  S5 -- "within threshold" --> CPB
  CPI4 --> S5
```

| Shape / style | Meaning |
|---|---|
| Stadium, white, thick border | Persona |
| Rectangle, amber | User action (manual) |
| Rectangle, blue | System action (automatic) |
| Parallelogram, green | Data element |
| Rectangle, red, dashed border | Constraint |
| Hexagon, purple | Connection point: data handed to or from another process, or between parts A and B |
| Solid arrow | Process flow; a label names the branch taken |
| Dotted arrow `reference` | Reference data read when the step runs |
| Dotted line, no head | Constraint attached to a step |


## Part B: sweep, convert, pay out

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  CPA{{"From part A<br/>[Connection point]<br/>Deposit cleared for the sweep"}}:::connect
  S1["Get the Venue's funding address<br/>[System action]"]:::auto
  S2["Sweep the deposit from custody to the Venue<br/>[System action]"]:::auto
  S3["Wait for the Venue to credit the deposit; post the sweep<br/>[System action]"]:::auto
  D1[/"Venue credit<br/>[Data element]"/]:::data
  S4["Place Venue Orders and post each fill<br/>[System action]"]:::auto
  D2[/"Fill: amount, proceeds, Venue fee<br/>[Data element]"/]:::data
  C1["Unfilled remainder re-priced, up to 5 Venue Orders by default<br/>[Constraint]"]:::constraint
  S5["Withdraw the proceeds less Margin and fees to the Recipient Address<br/>[System action]"]:::auto
  D3[/"Payout: amount, transaction hash, network fee<br/>[Data element]"/]:::data
  S6["Post the payout, its network fee and the Margin; Status Finished<br/>[System action]"]:::auto
  S7["Hold the Deposit Address through its cooldown, then release it<br/>[System action]"]:::auto
  D4[/"Status change<br/>[Data element]"/]:::data
  G(["Guest<br/>[Persona: external]<br/>Swaps one coin for another, no account"]):::actor
  A1["Follow the Status on the status page or tracker<br/>[User action]"]:::manual
  A2["Receive the coins in own wallet<br/>[User action]"]:::manual
  C2["Timers: 2 hours for sweep, credit and payout; 30 minutes for a Posting or Venue Order<br/>[Constraint]"]:::constraint
  CPO1{{"To P7 Operate<br/>[Connection point]<br/>Stopped step, shortfall Write-off"}}:::connect
  CPI1{{"From P7 Operate<br/>[Connection point]<br/>Retry or return order"}}:::connect
  CPO2{{"To P6 Notify the Guest<br/>[Connection point]<br/>Status change"}}:::connect

  CPA --> S1
  S1 --> S2
  S2 --> S3
  S3 --> D1
  D1 --> S4
  S4 --> D2
  C1 -.- S4
  D2 --> S5
  S5 --> D3
  D3 --> S6
  S6 --> S7
  S6 --> D4
  D4 --> CPO2
  D4 --> A1
  G --> A1
  D3 --> A2
  C2 -.- S3
  S3 -- "failed or late" --> CPO1
  S4 -- "failed or late" --> CPO1
  S5 -- "failed or late" --> CPO1
  CPI1 --> S4
```

| Shape / style | Meaning |
|---|---|
| Stadium, white, thick border | Persona |
| Rectangle, amber | User action (manual) |
| Rectangle, blue | System action (automatic) |
| Parallelogram, green | Data element |
| Rectangle, red, dashed border | Constraint |
| Hexagon, purple | Connection point: data handed to or from another process, or between parts A and B |
| Solid arrow | Process flow; a label names the branch taken |
| Dotted arrow `reference` | Reference data read when the step runs |
| Dotted line, no head | Constraint attached to a step |

## Narrative

Follow the **deposit**. The Guest sends coins to the Deposit Address. The custody vendor reports the transfer; custody-service fetches it again from the vendor and turns it into a deposit notification. A transfer the Exchange does not take as its own (another Asset, a second transfer, or an address no Exchange holds) goes to P5. A first deposit into an Expired Exchange inside its late-deposit window comes back from P5 and is handled like any deposit. The Exchange moves to Confirming and waits for its Asset's confirmations; a drop returns it to Waiting. The confirmed deposit is posted to the Ledger as owed to the Guest, then screened. Hold goes to an Operator's review (P7); refuse goes to a refund (P4). On proceed, the amount is checked against the pair's fresh limits and a fresh Estimate is compared with the one made at creation. If it is more than 2% worse for the Guest, the Exchange waits in Awaiting Approval; the Guest answers with the action secret or the token from an email (P6). A decline or 24 hours with no answer refunds the deposit (P4).

In part B the deposit is swept from custody to the Venue's funding address. The Venue's credit is watched for and the sweep is posted. Venue Orders convert the deposit; an unfilled remainder is re-priced into a new order, up to 5 by default, and each fill is posted. The proceeds, less the Margin and the fees we pay, are withdrawn to the Recipient Address. The payout, its network fee and the Margin are posted and the Exchange is Finished. Every Status change goes to P6, and the Guest follows it on the status page or the tracker. The Deposit Address is held through a cooldown, then released to the pool. Any step that fails or passes its timer stops the Exchange for an Operator (P7), who orders a retry or a return. The Guest sees "taking longer than usual" under the same Status.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| Send coins to the Deposit Address | User action | observed | README "How an Exchange works" |
| Learn of the transfer and match it | System action | observed | `deposit-notification`, `transfer-webhook-registration`, `extra-deposits`, `unassigned-deposits` specs |
| Record the deposit and wait for confirmations | System action | observed | `exchange-deposit`, `deposit-drop` specs |
| Post the deposit | System action | observed | `exchange-deposit` spec, "A confirmed deposit is recorded in the Ledger as owed to the Guest" |
| Screen the deposit | System action | observed | `exchange-deposit-screening`, `deposit-screening` specs |
| Check limits; compare a fresh Estimate | System action | observed | `exchange-refund` ("amount received is checked against the pair's fresh limits"), `exchange-approval` |
| Approve or decline | User action | observed | `exchange-approval` spec |
| Get funding address; sweep; wait for credit | System actions | observed | `venue-funding-address`, `exchange-sweep`, `custody-transfers`, `venue-deposit-credit` specs |
| Place Venue Orders and post fills | System action | observed | `exchange-conversion`, `venue-orders` specs |
| Withdraw the proceeds; post the payout | System actions | observed | `exchange-payout`, `venue-withdrawals` specs |
| Hold the Deposit Address through its cooldown | System action | observed | `deposit-address-cooldown` spec |
| Follow the Status | User action | observed | `exchange-status-page`, `exchange-tracker` specs |
| Status change | Data element | observed | `exchange-status-notifications` spec |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
