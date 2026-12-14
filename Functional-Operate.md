# P7 Operate

**Reader:** product and business stakeholders, and the people who run crypto-swap. **Question:** what does an Operator settle, and how is each action kept on record?

Observed in the specs `ops-console-access`, `ops-console-exchanges`, `exchange-review`, `compliance-review`, `exchange-operator-recovery`, `exchange-refund` (operator's Refund Address), `cooldown-deposit-review`, `unclaimed-funds` (late Refund Address), `extra-deposits`, `unassigned-deposits`, `write-offs`, `creation-pause`, `action-link-reissue` and `operator-audit-trail`.

The process is drawn in two parts: **A**, decisions on one Exchange; **B**, deposits, losses and creation.

## Part A: decisions on an Exchange

![P7 part A as numbered steps in lanes: Operator, system, data, rules, other processes](img/fn_operate_1.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| "If …" at the start of a card | The step or exit runs only on that branch; cards stacked in one column with "If" are alternatives |
| Purple `FROM` card | Connection point: data handed in from another process or part, at the step in its column |
| Purple `NEXT` card | Connection point: data handed on to another process or part; one without a number is a side exit on the branch it names |


## Part B: deposits, losses and creation

![P7 part B as numbered steps in lanes: Operator, system, data, rules, other processes](img/fn_operate_2.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| "If …" at the start of a card | The step or exit runs only on that branch; cards stacked in one column with "If" are alternatives |
| Purple `FROM` card | Connection point: data handed in from another process or part, at the step in its column |
| Purple `NEXT` card | Connection point: data handed on to another process or part; one without a number is a side exit on the branch it names |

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
