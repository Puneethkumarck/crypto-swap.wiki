# P5 Handle late, Extra, Cooldown and Unassigned deposits

**Reader:** product and business stakeholders. **Question:** what happens to coins that arrive when, where or in a form the Exchange did not expect?

Observed in the specs `exchange-workflow` (late-deposit window), `exchange-approval` (late deposit checked against the original Estimate), `extra-deposits`, `cooldown-deposit-review`, `cooldown-deposit-refund-pending`, `unclaimed-funds`, `unassigned-deposits`, `deposit-address-cooldown` and `write-offs`.

The words follow CONTEXT.md. A **late deposit** is a first deposit into an Expired Exchange inside its late-deposit window; it rejoins P3. An **Extra deposit** is one the Exchange did not take as its own. A **Cooldown deposit** is an Extra deposit in the Exchange's own Asset after the Exchange is done. An **Unassigned deposit** is one at an address no Exchange holds.

The process is drawn in two parts: **A** sorts the deposit and handles late and Unassigned deposits; **B** handles Extra and Cooldown deposits.

## Part A: sort, late and Unassigned deposits

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  CPI1{{"From P3 Execute an Exchange<br/>[Connection point]<br/>Deposit not taken by the Exchange"}}:::connect
  S1["Sort the deposit by address, Asset and the Exchange's Stage<br/>[System action]"]:::auto
  C1["Late-deposit window: 7 days after the deadline by default<br/>[Constraint]"]:::constraint
  CPO1{{"To P3 Execute an Exchange<br/>[Connection point]<br/>Late deposit"}}:::connect
  CPB{{"To part B<br/>[Connection point]<br/>Extra or Cooldown deposit"}}:::connect
  S2["Record an Unassigned deposit<br/>[System action]"]:::auto
  S3["Post it as owed to unknown senders once confirmed<br/>[System action]"]:::auto
  D1[/"Unassigned deposit<br/>[Data element]"/]:::data
  CPO2{{"To P7 Operate<br/>[Connection point]<br/>Deposit to return, pending Write-off"}}:::connect
  CPI2{{"From P7 Operate<br/>[Connection point]<br/>Return order with destination"}}:::connect
  S4["Screen the destination, send the deposit less its fee, post the return<br/>[System action]"]:::auto
  C2["Dropped after the return went out: a pending Write-off<br/>[Constraint]"]:::constraint
  X1(["Sender<br/>[Persona: external, unknown]<br/>Whoever sent the coins"]):::actor
  A1["Receive the returned coins<br/>[User action]"]:::manual

  CPI1 --> S1
  C1 -.- S1
  S1 -- "Expired, inside the window, first deposit" --> CPO1
  S1 -- "address held by an Exchange" --> CPB
  S1 -- "no Exchange holds the address" --> S2
  S2 --> S3
  S3 --> D1
  D1 --> CPO2
  CPI2 --> S4
  C2 -.- S4
  S4 -- "dropped after return" --> CPO2
  S4 --> A1
  X1 --> A1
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


## Part B: Extra and Cooldown deposits

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  CPA{{"From part A<br/>[Connection point]<br/>Extra or Cooldown deposit"}}:::connect
  S1["Record the Extra deposit, start its own Workflow, post it as owed to the Guest<br/>[System action]"]:::auto
  C1["While an Extra deposit is open, or a Cooldown deposit is under review, the Exchange shows Verifying<br/>[Constraint]"]:::constraint
  S2["Screen the Cooldown deposit<br/>[System action]"]:::auto
  S3["Screen the Refund Address on file again and refund the deposit<br/>[System action]"]:::auto
  S4["Wait in Refund Pending for a Refund Address<br/>[System action]"]:::auto
  G(["Guest<br/>[Persona: external]<br/>Swaps one coin for another, no account"]):::actor
  A1["Give a Refund Address on the status page<br/>[User action]"]:::manual
  C2["Holding-move delay, 7 days by default; only if worth twice the network fee<br/>[Constraint]"]:::constraint
  S5["Move the deposit to the holding wallet and release the Deposit Address<br/>[System action]"]:::auto
  D1[/"Claim on the holding wallet, never expires<br/>[Data element]"/]:::data
  S6["Refund from the holding wallet once the Operator releases the address<br/>[System action]"]:::auto
  S7["Restart the Deposit Address cooldown<br/>[System action]"]:::auto
  CPO1{{"To P7 Operate<br/>[Connection point]<br/>Extra deposit to return or close, held Cooldown deposit, late Refund Address"}}:::connect
  CPI1{{"From P7 Operate<br/>[Connection point]<br/>Return, close, review decision, released address"}}:::connect
  CPO2{{"To P6 Notify the Guest<br/>[Connection point]<br/>Status change"}}:::connect
  CPI2{{"From P6 Notify the Guest<br/>[Connection point]<br/>Action token"}}:::connect

  CPA --> S1
  C1 -.- S1
  S1 -- "another Asset, or the Exchange in progress" --> CPO1
  S1 -- "own Asset, Exchange done: Cooldown deposit" --> S2
  S2 -- "hold or refuse" --> CPO1
  S2 -- "proceed, Refund Address on file" --> S3
  S2 -- "proceed, none on file" --> S4
  S4 --> CPO2
  CPI2 -.->|reference| A1
  G --> A1
  A1 -- "before the move" --> S3
  C2 -.- S4
  S4 -- "delay passed" --> S5
  S5 --> D1
  A1 -- "after the move" --> CPO1
  CPI1 --> S6
  D1 --> S6
  CPI1 -- "refund or return" --> S3
  S3 --> S7
  S6 --> S7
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

Follow **a deposit the Exchange did not expect**. P3 hands it over when it does not take the transfer as the Exchange's deposit. If the Exchange is Expired and the deposit is its first, inside the late-deposit window (7 days by default), it is a late deposit and goes back to P3, where its fresh Estimate is compared with the original. If no Exchange holds the address, it is an Unassigned deposit: recorded, posted to `OWED_TO_UNKNOWN_SENDERS` once confirmed, and listed for an Operator. The Operator orders a return to an address they give; the destination is screened, the deposit is sent less its fee and the return is posted. If the deposit is dropped by the chain after the return went out, the loss becomes a pending Write-off for an Operator (P7).

Any other transfer to an Exchange's Deposit Address is an Extra deposit (part B). It gets its own record and Workflow and is posted to `OWED_TO_GUESTS`, and the Exchange shows Verifying while it is open. One in another Asset, or received while the Exchange is in progress, waits for an Operator to return or close it. One in the Exchange's own Asset after it is done is a Cooldown deposit. It is screened. Hold or refuse goes to an Operator's review: refund, keep (blocked, with a report due) or screen again. On proceed, it is refunded to the Refund Address on file after that address is screened again. With no address on file it waits in Refund Pending and the Guest is told (P6). The Guest gives an address on the status page. After the holding-move delay, a deposit worth twice the network fee is moved to the holding wallet and its Deposit Address is released. The Guest's claim never expires: a later address is held for an Operator, who releases it, and the refund is sent from the holding wallet. Each settled Cooldown deposit restarts the Deposit Address cooldown.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| Sender | Persona (external, unknown) | observed | `unassigned-deposits` spec |
| Sort the deposit | System action | observed | `extra-deposits`, `unassigned-deposits`, `exchange-workflow` specs; `DepositNotificationConsumer` |
| Record and post an Unassigned deposit | System actions | observed | `unassigned-deposits` spec |
| Screen the destination, send, post the return | System action | observed | `unassigned-deposits`, `extra-deposits` specs ("return destination is screened") |
| Record the Extra deposit, start its Workflow, post it | System action | observed | `extra-deposits` spec |
| Screen the Cooldown deposit; refund it | System actions | observed | `extra-deposits` spec, "A cooldown deposit is screened once posted" |
| Wait in Refund Pending; move to the holding wallet | System actions | observed | `cooldown-deposit-refund-pending`, `unclaimed-funds` specs |
| Refund from the holding wallet | System action | observed | `unclaimed-funds` spec |
| Restart the Deposit Address cooldown | System action | observed | `extra-deposits` spec, "Each settled cooldown deposit restarts the cooldown" |
| Claim on the holding wallet | Data element | observed | `unclaimed-funds` spec, "The claim on a moved deposit does not expire" |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
