# P5 Handle late, Extra, Cooldown and Unassigned deposits

**Reader:** product and business stakeholders. **Question:** what happens to coins that arrive when, where or in a form the Exchange did not expect?

Observed in the specs `exchange-workflow` (late-deposit window), `exchange-approval` (late deposit checked against the original Estimate), `extra-deposits`, `cooldown-deposit-review`, `cooldown-deposit-refund-pending`, `unclaimed-funds`, `unassigned-deposits`, `deposit-address-cooldown` and `write-offs`.

The words follow CONTEXT.md. A **late deposit** is a first deposit into an Expired Exchange inside its late-deposit window; it rejoins P3. An **Extra deposit** is one the Exchange did not take as its own. A **Cooldown deposit** is an Extra deposit in the Exchange's own Asset after the Exchange is done. An **Unassigned deposit** is one at an address no Exchange holds.

The process is drawn in two parts: **A** sorts the deposit and handles late and Unassigned deposits; **B** handles Extra and Cooldown deposits.

## Part A: sort, late and Unassigned deposits

![P5 part A as numbered steps in lanes: Sender, system, data, rules, other processes](img/fn_handle_irregular_deposits_1.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| "If …" at the start of a card | The step or exit runs only on that branch; cards stacked in one column with "If" are alternatives |
| Purple `FROM` card | Connection point: data handed in from another process or part, at the step in its column |
| Purple `NEXT` card | Connection point: data handed on to another process or part; one without a number is a side exit on the branch it names |


## Part B: Extra and Cooldown deposits

![P5 part B as numbered steps in lanes: Guest, system, data, rules, other processes](img/fn_handle_irregular_deposits_2.svg)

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
