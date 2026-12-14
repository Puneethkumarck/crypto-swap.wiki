# P4 Refund a deposit

**Reader:** product and business stakeholders. **Question:** how does a Guest get their deposit back when the Exchange cannot complete before the sweep?

Observed in the specs `exchange-refund`, `refund-screening`, `exchange-approval` (decline and no answer), `exchange-review` (refund decision), `unclaimed-funds` and `deposit-address-cooldown`. A return of a deposit already swept to the Venue is an Operator's order in P7 ([operate.md](Functional-Operate)).

![P4 Refund a deposit as numbered steps in lanes: Guest, system, data, rules, other processes](img/fn_refund_a_deposit.svg)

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
