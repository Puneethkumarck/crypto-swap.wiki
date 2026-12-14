# P6 Notify the Guest

**Reader:** product and business stakeholders. **Question:** how does a Guest with no account learn that their Exchange needs them, or is done?

Observed in the specs `exchange-status-notifications`, `exchange-notices`, `action-tokens` and `action-link-reissue`, and in [ADR-0007](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0007-reaching-guests-without-accounts.md) and [ADR-0028](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0028-email-notices-go-through-postmarks-http-api.md).

![P6 Notify the Guest as numbered steps in lanes: Guest, system, data, rules, other processes](img/fn_notify_the_guest.svg)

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
