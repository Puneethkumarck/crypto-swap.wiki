# P3 Execute an Exchange

**Reader:** product and business stakeholders. **Question:** what happens between the Guest's deposit and the payout, and where can it stop?

The process is drawn in two parts so each stays readable: **A**, from the deposit to the decision to sweep; **B**, from the sweep to the payout. Part A hands over to part B through the connection point "Deposit cleared for the sweep".

Observed in the specs `transfer-webhook-registration`, `deposit-notification`, `exchange-deposit`, `deposit-drop`, `ledger-postings`, `exchange-deposit-screening`, `deposit-screening`, `exchange-refund` (limits check), `exchange-approval`, `exchange-sweep`, `venue-funding-address`, `custody-transfers`, `venue-deposit-credit`, `exchange-conversion`, `venue-orders`, `exchange-payout`, `venue-withdrawals`, `deposit-address-cooldown`, `exchange-status-page` and `exchange-tracker`.

## Part A: deposit, screen, re-check

![P3 part A as numbered steps in lanes: Guest, system, data, rules, other processes](img/fn_execute_an_exchange_1.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| "If …" at the start of a card | The step or exit runs only on that branch; cards stacked in one column with "If" are alternatives |
| Purple `FROM` card | Connection point: data handed in from another process or part, at the step in its column |
| Purple `NEXT` card | Connection point: data handed on to another process or part; one without a number is a side exit on the branch it names |


## Part B: sweep, convert, pay out

![P3 part B as numbered steps in lanes: Guest, system, data, rules, other processes](img/fn_execute_an_exchange_2.svg)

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
