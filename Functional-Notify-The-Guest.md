# P6 Notify the Guest

**Reader:** product and business stakeholders. **Question:** how does a Guest with no account learn that their Exchange needs them, or is done?

Observed in the specs `exchange-status-notifications`, `exchange-notices`, `action-tokens` and `action-link-reissue`, and in [ADR-0007](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0007-reaching-guests-without-accounts.md) and [ADR-0028](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0028-email-notices-go-through-postmarks-http-api.md).

```mermaid
flowchart TD
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef manual fill:#fde68a,stroke:#92400e
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef data fill:#bbf7d0,stroke:#166534
  classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
  classDef connect fill:#e9d5ff,stroke:#6b21a8

  CPI1{{"From P3, P4 and P5<br/>[Connection point]<br/>Status change"}}:::connect
  CPI2{{"From P7 Operate<br/>[Connection point]<br/>Action link reissue"}}:::connect
  S1["Publish the Status change<br/>[System action]"]:::auto
  D1[/"Status change<br/>[Data element]"/]:::data
  S2["Decide which notice is due from the Exchange's own Status<br/>[System action]"]:::auto
  C1["Only approval needed, Refund Address needed, or finished; only with an email; each at most once<br/>[Constraint]"]:::constraint
  S3["Make an action token for a notice that asks for an answer<br/>[System action]"]:::auto
  D2[/"Action token<br/>[Data element]"/]:::data
  C2["Token works for a limited time, 7 days by default; only its hash is kept<br/>[Constraint]"]:::constraint
  S4["Compose and send the email through the email vendor<br/>[System action]"]:::auto
  D3[/"Email notice<br/>[Data element]"/]:::data
  C3["A recipient the vendor will not deliver to is recorded, not retried<br/>[Constraint]"]:::constraint
  G(["Guest<br/>[Persona: external]<br/>Gave an email"]):::actor
  A1["Open the link in the email<br/>[User action]"]:::manual
  DL(["Delegate<br/>[Persona: external, planned]<br/>AI agent acting for a Guest"]):::actor
  CPO1{{"To P3 Execute an Exchange<br/>[Connection point]<br/>Action token for the approval"}}:::connect
  CPO2{{"To P4 Refund a deposit<br/>[Connection point]<br/>Action token for the Refund Address"}}:::connect
  CPO3{{"To P5 Irregular deposits<br/>[Connection point]<br/>Action token for a Cooldown deposit's Refund Address"}}:::connect

  CPI1 --> S1
  S1 --> D1
  D1 --> S2
  C1 -.- S2
  S2 -- "notice due" --> S3
  S3 --> D2
  C2 -.- D2
  D2 --> S4
  CPI2 --> S3
  S4 --> D3
  C3 -.- S4
  D3 --> A1
  G --> A1
  A1 --> CPO1
  A1 --> CPO2
  A1 --> CPO3
  D1 -.->|"planned: Status webhooks (ADR-0006)"| DL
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
| Dotted arrow with `planned` | A flow decided but not built |
| Dotted line, no head | Constraint attached to an element |

## Narrative

Follow the **Status change**. Every time an Exchange's Guest-facing Status changes in P3, P4 or P5, exchange-service publishes the change through its outbox. The Notifier reads it on a consumer group of its own and decides from the Exchange record whether one of three notices is due: approval needed, Refund Address needed, or finished. It sends nothing for an Exchange with no email, and each notice at most once. A notice that asks for an answer carries a new action token, which works for 7 days by default; only its hash is kept. The email goes out through Postmark. The Guest opens the link and answers in P3 (approve or decline) or gives a Refund Address in P4 or P5. An Operator can also have a new action link emailed (P7) while the Exchange waits for the Guest; the Operator never sees the token. A Delegate would follow the same Status changes by webhook; that is planned (ADR-0006).

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| Publish the Status change | System action | observed | `exchange-status-notifications` spec |
| Decide which notice is due | System action | observed | `exchange-notices` spec, "The Status topic is consumed for email notices" |
| Make an action token | System action | observed | `exchange-notices`, `action-tokens` specs |
| Compose and send the email | System action | observed | `exchange-notices` spec, ADR-0028 |
| Email notice | Data element | observed | `exchange-notices` spec |
| Open the link in the email | User action | observed | `action-tokens` spec |
| Status webhooks to a Delegate | Data flow | planned | ADR-0006, `exchange-status-notifications` spec |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
