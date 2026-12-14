# Domain: personas, processes and outcomes

The input of the functional view. It was read from the system, not taken from product owners: [README.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/README.md), [CONTEXT.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/CONTEXT.md), the capability specs in [openspec/specs](https://github.com/Puneethkumarck/crypto-swap/tree/main/openspec/specs) and the ADRs in [docs/adr](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/adr). Every entry is tagged `observed` with its source, or `assumed`.

Domain words follow CONTEXT.md: Guest (not user), Estimate (not quote), Venue Order (not order), Posting (not transaction).

## Personas

| Persona | Kind | Goal | Reaches the system through | State | Source |
|---|---|---|---|---|---|
| Guest | External person | Swap one coin for another into their own wallet, with no account | The website and the Guest API `/v1/guest/**`; email notices | observed | CONTEXT.md, `website`, `guest-estimate`, `exchange-creation` specs |
| Delegate | External AI agent acting for a Guest | Create and follow an Exchange for a Guest, with a Minimum Receive | The same Guest API, plus Status webhooks | planned (decided, not built) | [ADR-0006](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0006-delegates-are-an-additional-layer.md), CONTEXT.md |
| Operator | Internal person | Settle what the system cannot settle alone: reviews, stopped steps, returns, losses, pauses | The Ops Console API `/ops/v1/**` with an operator key | observed | [ADR-0025](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0025-operators-are-admitted-by-a-key-from-configuration.md), `ops-console-access` spec |

An unknown **Sender** takes part in P5: whoever sent coins to an address no Exchange holds (observed, `unassigned-deposits` spec). The system never knows who it is; an Operator returns the coins to an address they give.

Other parties take part in the processes as external systems, not personas: the Guest's wallet and the blockchain networks, BitGo (custody), Binance (the Venue), Didit (screening) and Postmark (email). See [l1-system-context.md](Context-L1-System-Context).

## Processes

| # | Process | Primary persona | Trigger | Outcome | Diagram | Specs (observed) |
|---|---|---|---|---|---|---|
| P1 | Get an Estimate | Guest | The Guest picks a pair and an amount | The Guest sees an Estimate with the pair's minimum and maximum | [get-an-estimate.md](Functional-Get-An-Estimate) | `guest-estimate`, `exchange-form`, `venue-quote` |
| P2 | Create an Exchange | Guest | The Guest confirms addresses and email | An Exchange with an Exchange ID, a Deposit Address, a deadline and a private link with the action secret | [create-an-exchange.md](Functional-Create-An-Exchange) | `exchange-creation`, `exchange-creation-website`, `address-validation`, `deposit-address-pool`, `creation-limits`, `creation-pause`, `compliance-screening`, `exchange-workflow` |
| P3 | Execute an Exchange | Guest | The Guest's coins reach the Deposit Address | The bought coins are in the Recipient Address and every movement is posted in the Ledger (Status Finished) | [execute-an-exchange.md](Functional-Execute-An-Exchange) | `deposit-notification`, `transfer-webhook-registration`, `exchange-deposit`, `deposit-drop`, `exchange-deposit-screening`, `deposit-screening`, `exchange-approval`, `exchange-sweep`, `venue-funding-address`, `custody-transfers`, `venue-deposit-credit`, `exchange-conversion`, `venue-orders`, `exchange-payout`, `venue-withdrawals`, `ledger-postings`, `ledger-service`, `deposit-address-cooldown`, `exchange-status-page`, `exchange-tracker` |
| P4 | Refund a deposit | Guest | The Exchange cannot complete before the sweep: amount outside the limits, declined or unanswered Estimate, compliance refusal | The deposit is back at the Refund Address, less the network fee for BTC and ETH, with no Margin (Status Refunded) | [refund-a-deposit.md](Functional-Refund-A-Deposit) | `exchange-refund`, `refund-screening`, `exchange-approval`, `exchange-review`, `unclaimed-funds` |
| P5 | Handle late, Extra, Cooldown and Unassigned deposits | Guest (sender) | Coins arrive that the Exchange did not expect, or at an address no Exchange holds | Every such deposit is posted and either joins its Exchange (late deposit), is refunded (Cooldown deposit), is returned or closed by an operator (Extra, Unassigned), or waits in the holding wallet with a claim that never expires | [handle-irregular-deposits.md](Functional-Handle-Irregular-Deposits) | `extra-deposits`, `cooldown-deposit-review`, `cooldown-deposit-refund-pending`, `unclaimed-funds`, `unassigned-deposits`, `deposit-address-cooldown`, `exchange-workflow` |
| P6 | Notify the Guest | Guest | An Exchange's Status changes, or an operator reissues an action link | The Guest who gave an email gets at most one notice of each kind, with an action token when it asks for an answer | [notify-the-guest.md](Functional-Notify-The-Guest) | `exchange-status-notifications`, `exchange-notices`, `action-tokens`, `action-link-reissue` |
| P7 | Operate | Operator | A held review, a stopped step, a deposit to return or close, a pending Write-off, an incident | The case is settled and an audit record of the operator's action exists | [operate.md](Functional-Operate) | `ops-console-access`, `ops-console-exchanges`, `exchange-review`, `compliance-review`, `exchange-operator-recovery`, `cooldown-deposit-review`, `write-offs`, `creation-pause`, `operator-audit-trail`, `action-link-reissue`, `unclaimed-funds` |

Specs that describe how the system is built, not what it does for a persona, are out of this view: `agent-guardrails`, `architecture-rules`, `build-harness`, `custody-service`. `information-pages` and `website` support P1 and P2 (the Guest reads how it works, FAQ, terms, privacy, AML/KYC and support pages); they add no action that produces data.

## Outcomes and the Statuses that show them

| Outcome | Status the Guest sees | Process |
|---|---|---|
| Coins bought and paid out | Finished | P3 |
| No deposit before the deadline and none in the late-deposit window | Expired | P3, P5 |
| Deposit refunded | Refunded (via Failed or Refund Pending) | P4 |
| Waiting for the Guest's answer to a worse Estimate | Awaiting Approval | P3 |
| Held by screening, or an Extra or held Cooldown deposit open | Verifying | P3, P5, P7 |
| A step failed or passed its timer | the same Status, shown as taking longer than usual | P7 |

## Rules that change the flow (constraints)

| Constraint | Effect | Source |
|---|---|---|
| Floating rates only, Margin built into the rate | No fixed rate; the Estimate is not a guarantee | [ADR-0003](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0003-floating-rates-only-in-v1.md) |
| Drift over the threshold (2% by default) against the Guest before the sweep | Awaiting Approval; decline or 24 hours with no answer refunds | `exchange-approval` |
| Creation limits per keyed IP hash, creation pause per pair | Creation refused | [ADR-0027](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0027-creation-limits-key-on-a-keyed-hash-of-an-ingress-set-ip.md), `creation-pause` |
| Exchange ID lets a Guest view; action secret or action token lets them act | Approval and Refund Address need the secret | [ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md) |
| Screening decides proceed, hold or refuse | Hold goes to an operator; refuse refunds | `compliance-screening` |
| Refund Address screened again before every refund and return | A refund that does not clear waits for an operator | `refund-screening` |
| Step timers: 30 minutes for a Posting, screening or Venue Order; 2 hours for sweep, Venue credit, payout and refund | A late step stops for an operator | README, `exchange-operator-recovery` |
| Up to 5 Venue Orders by default | Unfilled remainder re-priced, then an operator | `exchange-conversion` |
| Late-deposit window, 7 days by default | A first deposit in the window rejoins P3 | `exchange-workflow` |
| Holding-move delay, 7 days by default; deposit must pay twice the network fee | An unclaimed deposit (the Exchange's own, P4, or a Cooldown deposit, P5) moves to the holding wallet, or nothing is refunded | `cooldown-deposit-refund-pending`, `unclaimed-funds` |
| Loss with no one to owe it to | Pending Write-off; only an operator's approval posts it to `LOSSES` | [ADR-0031](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0031-losses-are-written-off-after-an-operator-approves.md) |
| Every operator action audited in the transaction of its change | Audit record exists for every Ops action | [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md) |

## Assumed

- The Operator works through an HTTP client of their own choosing. No Ops Console screen exists in this repository; only the `/ops/v1/**` API does (assumed, see open questions in [README.md](Functional)).
- The Delegate's flows are drawn only where ADR-0006 states them (Minimum Receive at creation, Status followed). Its webhooks are not built.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
