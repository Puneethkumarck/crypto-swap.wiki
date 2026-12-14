# P2 Create an Exchange

**Reader:** product and business stakeholders. **Question:** how does a Guest, with no account, get a Deposit Address and a way back to their Exchange?

Observed in the specs `exchange-creation-website`, `exchange-creation`, `creation-limits`, `creation-pause`, `address-validation`, `compliance-screening`, `deposit-address-pool`, `exchange-workflow` and `exchange-tracker`.

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  CPI1{{"From P1 Get an Estimate<br/>[Connection point]<br/>Estimate"}}:::connect
  CPI2{{"From P7 Operate<br/>[Connection point]<br/>Creation pause"}}:::connect
  G(["Guest<br/>[Persona: external]<br/>Has an Estimate"]):::actor
  DL(["Delegate<br/>[Persona: external, planned]<br/>AI agent for a Guest"]):::actor
  A1["Give Recipient Address, optional Refund Address and email<br/>[User action]"]:::manual
  D1[/"Recipient Address, Refund Address, email<br/>[Data element]"/]:::data
  A2["Review and confirm<br/>[User action]"]:::manual
  S1["Make the action secret and idempotency key in the browser<br/>[System action]"]:::auto
  D2[/"Action secret<br/>[Data element]"/]:::data
  S2["Check creation limits and pause<br/>[System action]"]:::auto
  C1["Attempts and open Exchanges capped per keyed IP hash (ADR-0027); paused pair refused<br/>[Constraint]"]:::constraint
  S3["Make a fresh Estimate, validate and screen the addresses<br/>[System action]"]:::auto
  C2["Invalid or not cleared address: creation refused, no Deposit Address taken<br/>[Constraint]"]:::constraint
  S4["Reserve a Deposit Address from the pool<br/>[System action]"]:::auto
  D3[/"Deposit Address<br/>[Data element]"/]:::data
  S5["Record the Exchange with the secret's hash and start its Workflow<br/>[System action]"]:::auto
  D4[/"Exchange ID, deadline, amount to send<br/>[Data element]"/]:::data
  S6["Show deposit instructions and the private link; keep the Exchange in this browser<br/>[System action]"]:::auto
  A3["Save the private link<br/>[User action]"]:::manual
  D5[/"Private link: Exchange ID with the secret in the fragment<br/>[Data element]"/]:::data
  CPO1{{"To P3 Execute an Exchange<br/>[Connection point]<br/>Exchange ID, Deposit Address, deadline"}}:::connect

  CPI1 --> G
  G --> A1
  DL -.->|"planned: same Guest API with a Minimum Receive (ADR-0006)"| A2
  A1 --> D1
  D1 --> A2
  A2 --> S1
  S1 --> D2
  D2 --> S2
  CPI2 -.->|reference| S2
  C1 -.- S2
  S2 --> S3
  C2 -.- S3
  S3 --> S4
  S4 --> D3
  D3 --> S5
  S5 --> D4
  D4 --> S6
  S6 --> A3
  A3 --> D5
  D4 --> CPO1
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
| Dotted arrow with `planned` | A flow decided but not built |
| Dotted line, no head | Constraint attached to a step |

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
