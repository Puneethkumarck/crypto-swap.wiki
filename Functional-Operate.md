# P7 Operate

**Reader:** product and business stakeholders, and the people who run crypto-swap. **Question:** what does an Operator settle, and how is each action kept on record?

Observed in the specs `ops-console-access`, `ops-console-exchanges`, `exchange-review`, `compliance-review`, `exchange-operator-recovery`, `exchange-refund` (operator's Refund Address), `cooldown-deposit-review`, `unclaimed-funds` (late Refund Address), `extra-deposits`, `unassigned-deposits`, `write-offs`, `creation-pause`, `action-link-reissue` and `operator-audit-trail`.

The process is drawn in two parts: **A**, decisions on one Exchange; **B**, deposits, losses and creation.

## Part A: decisions on an Exchange

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  O(["Operator<br/>[Persona: internal]<br/>Holds an operator key"]):::actor
  S1["Admit the operator by key hash and name them<br/>[System action]"]:::auto
  C1["Key from configuration, only its SHA-256 kept (ADR-0025)<br/>[Constraint]"]:::constraint
  CPI1{{"From P3 Execute an Exchange<br/>[Connection point]<br/>Held review, stopped step"}}:::connect
  CPI2{{"From P4 Refund a deposit<br/>[Connection point]<br/>Stopped refund"}}:::connect
  A1["Find the Exchange; read its Postings and compliance record<br/>[User action]"]:::manual
  A2["Decide the review: release or refund; link a KYC document<br/>[User action]"]:::manual
  D1[/"Review decision<br/>[Data element]"/]:::data
  S2["Record the decision in the compliance record<br/>[System action]"]:::auto
  A3["Order a retry, or a return of the deposit from the Venue<br/>[User action]"]:::manual
  A4["Give a Refund Address or release one the Guest gave<br/>[User action]"]:::manual
  A5["Have a new action link emailed to the Guest<br/>[User action]"]:::manual
  S3["Record the operator action with the change<br/>[System action]"]:::auto
  D2[/"Operator action record<br/>[Data element]"/]:::data
  C2["Same transaction as the change, except a KYC link, recorded once compliance-service answers (ADR-0026)<br/>[Constraint]"]:::constraint
  CPO1{{"To P3 Execute an Exchange<br/>[Connection point]<br/>Release decision, retry or return order"}}:::connect
  CPO2{{"To P4 Refund a deposit<br/>[Connection point]<br/>Refund decision, Refund Address"}}:::connect
  CPO3{{"To P6 Notify the Guest<br/>[Connection point]<br/>Action link reissue"}}:::connect

  O --> S1
  C1 -.- S1
  S1 --> A1
  CPI1 --> A1
  CPI2 --> A1
  A1 --> A2
  A2 --> D1
  D1 --> S2
  S2 -- "release" --> CPO1
  S2 -- "refund" --> CPO2
  A1 --> A3
  A3 --> CPO1
  A1 --> A4
  A4 --> CPO2
  A1 --> A5
  A5 --> CPO3
  S2 --> S3
  A3 --> S3
  A4 --> S3
  A5 --> S3
  S3 --> D2
  C2 -.- S3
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
| Dotted line, no head | Constraint attached to a step |


## Part B: deposits, losses and creation

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  O(["Operator<br/>[Persona: internal]<br/>Admitted by key"]):::actor
  CPI1{{"From P5 Irregular deposits<br/>[Connection point]<br/>Deposit to return or close, held Cooldown deposit, late Refund Address, pending Write-off"}}:::connect
  CPI2{{"From P3 Execute an Exchange<br/>[Connection point]<br/>Shortfall Write-off"}}:::connect
  A1["List Unassigned deposits, Write-offs and pauses<br/>[User action]"]:::manual
  A2["Return or close an Extra deposit; return an Unassigned deposit<br/>[User action]"]:::manual
  A3["Decide a held Cooldown deposit: refund, keep or screen again; record the report<br/>[User action]"]:::manual
  A4["Release or refuse a late Refund Address<br/>[User action]"]:::manual
  A5["Approve or reject a pending Write-off<br/>[User action]"]:::manual
  D1[/"Write-off<br/>[Data element]"/]:::data
  S1["Post the approved loss to LOSSES<br/>[System action]"]:::auto
  C1["Only an operator's approval posts a loss (ADR-0031)<br/>[Constraint]"]:::constraint
  A6["Pause or resume creation for all pairs or one pair<br/>[User action]"]:::manual
  D2[/"Creation pause<br/>[Data element]"/]:::data
  S2["Record the operator action with the change<br/>[System action]"]:::auto
  D3[/"Operator action record<br/>[Data element]"/]:::data
  CPO1{{"To P5 Irregular deposits<br/>[Connection point]<br/>Return, close, review decision, released address"}}:::connect
  CPO2{{"To P2 Create an Exchange<br/>[Connection point]<br/>Creation pause"}}:::connect

  O --> A1
  CPI1 --> A1
  CPI2 --> D1
  A1 --> A2
  A1 --> A3
  A1 --> A4
  A1 --> A5
  A1 --> A6
  A2 --> CPO1
  A3 --> CPO1
  A4 --> CPO1
  D1 --> A5
  A5 -- "approve" --> S1
  C1 -.- S1
  A6 --> D2
  D2 --> CPO2
  A2 --> S2
  A3 --> S2
  A4 --> S2
  A5 --> S2
  A6 --> S2
  S2 --> D3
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
| Dotted line, no head | Constraint attached to a step |

## Narrative

Follow the **operator action record**. An Operator calls the Ops Console API with their key; exchange-service admits them by the key's hash and names them, and that name goes on everything they do. Cases come from the other processes. A screening hold, a stopped step or a stopped refund (P3, P4) is decided on one Exchange: the Operator reads its Postings and compliance record, then releases or refunds a held review (the decision is first recorded in compliance-service), orders a retry or a return from the Venue, gives or releases a Refund Address, or has a new action link emailed (P6). Deposits and losses come from P5 and P3: the Operator returns or closes Extra deposits, returns Unassigned deposits, decides held Cooldown deposits, releases late Refund Addresses, and approves or rejects pending Write-offs. Only an approval posts a loss to `LOSSES`. The Operator can also pause creation for all pairs or one pair; P2 then refuses new Exchanges while open ones carry on. Every action writes an operator action record in the same transaction as its change. The one exception is linking a KYC document: that record is written once compliance-service answers.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| Operator | Persona | observed | `ops-console-access` spec |
| Admit the operator | System action | observed | `ops-console-access` spec, ADR-0025 |
| Find the Exchange; read Postings and compliance record | User action | observed | `ops-console-exchanges` spec |
| Decide the review; link a KYC document | User action | observed | `exchange-review`, `compliance-review` specs |
| Order a retry or a return | User action | observed | `exchange-operator-recovery` spec |
| Give or release a Refund Address | User action | observed | `exchange-refund`, `exchange-operator-recovery`, `unclaimed-funds` specs |
| Have a new action link emailed | User action | observed | `action-link-reissue` spec |
| Return or close Extra and Unassigned deposits | User action | observed | `extra-deposits`, `unassigned-deposits` specs |
| Decide a held Cooldown deposit | User action | observed | `cooldown-deposit-review` spec |
| Approve or reject a Write-off; post to `LOSSES` | User action, system action | observed | `write-offs` spec, ADR-0031 |
| Pause or resume creation | User action | observed | `creation-pause` spec |
| Record the operator action | System action | observed | `operator-audit-trail` spec, ADR-0026 |
| The Operator's client (console screen or HTTP tool) | Tool | assumed | no Ops Console screen exists in this repository |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
