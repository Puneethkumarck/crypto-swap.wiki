# Exchange Stages and the Status each maps to

**Reader:** developers, operators and support. **Question:** which Stages can an Exchange be in, which Status does the Guest see for each, and what changes the shown Status on top of the Stage?

Source: `Exchange.Stage` and `Exchange.Stage.status()` in `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/model/core/Exchange.java` (observed). There are 73 Stages and 11 Statuses. Every Stage maps to exactly one Status. The compiler enforces this, because `status()` is an exhaustive `switch`. The transitions are the `Exchange.STATE_MACHINE` table in the same file. The diagram draws the main path and the main branches only. Most `*_FAILED` Stages can also go back to their `*_TRIGGERED` Stage (a retry) and forward to their `*_COMPLETED` Stage (a late success). Those arrows are left out. The exceptions: `PAYOUT_POSTING_FAILED`, `HOLDING_POSTING_FAILED` and `VENUE_RETURN_POSTING_FAILED` can only go forward, and `VENUE_RETURN_SHORTFALL_FAILED` can only go back.

```mermaid
flowchart TB
  subgraph ST_WAITING["Waiting"]
    AWAITING_DEPOSIT
  end
  subgraph ST_EXPIRED["Expired"]
    EXPIRED
  end
  subgraph ST_CONFIRMING["Confirming"]
    DEPOSIT_CONFIRMING --> DEPOSIT_CONFIRMED --> DEPOSIT_POSTING_TRIGGERED --> DEPOSIT_POSTING_COMPLETED --> DEPOSIT_SCREENING_TRIGGERED --> DEPOSIT_SCREENING_COMPLETED
    DEPOSIT_POSTING_FAILED
    DEPOSIT_SCREENING_FAILED
  end
  subgraph ST_VERIFYING["Verifying"]
    DEPOSIT_HELD
    DEPOSIT_RELEASED
    DEPOSIT_REFUSED
  end
  subgraph ST_AWAITING_APPROVAL["Awaiting Approval"]
    AWAITING_APPROVAL
  end
  subgraph ST_EXCHANGING["Exchanging"]
    SWEEP_TRIGGERED --> SWEEP_COMPLETED --> VENUE_CREDIT_TRIGGERED --> VENUE_CREDIT_COMPLETED --> SWEEP_POSTING_TRIGGERED --> SWEEP_POSTING_COMPLETED --> VENUE_ORDER_TRIGGERED --> VENUE_ORDER_COMPLETED --> VENUE_ORDER_POSTING_TRIGGERED --> VENUE_ORDER_POSTING_COMPLETED
    SWEEP_FAILED
    VENUE_CREDIT_FAILED
    SWEEP_POSTING_FAILED
    VENUE_ORDER_FAILED
    VENUE_ORDER_POSTING_FAILED
  end
  subgraph ST_SENDING["Sending"]
    PAYOUT_TRIGGERED
    PAYOUT_FAILED
  end
  subgraph ST_FINISHED["Finished (final)"]
    PAYOUT_COMPLETED --> PAYOUT_POSTING_TRIGGERED --> PAYOUT_POSTING_COMPLETED
    PAYOUT_POSTING_FAILED
  end
  subgraph ST_REFUND_PENDING["Refund Pending"]
    REFUND_ADDRESS_MISSING
    REFUND_SCREENING_TRIGGERED --> REFUND_SCREENING_COMPLETED
    REFUND_SCREENING_FAILED
    UNAPPROVED_REFUND_TRIGGERED
    HOLDING_MOVE_TRIGGERED --> HOLDING_MOVE_COMPLETED --> HOLDING_POSTING_TRIGGERED --> HOLDING_POSTING_COMPLETED --> HOLDING_REFUND_TRIGGERED
    HOLDING_MOVE_FAILED
    HOLDING_POSTING_FAILED
    VENUE_RETURN_ADDRESS_MISSING
  end
  subgraph ST_FAILED["Failed"]
    REFUND_TRIGGERED
    REFUND_FAILED
    REFUND_UNAVAILABLE
    VENUE_RETURN_TRIGGERED
    VENUE_RETURN_FAILED
    VENUE_SELL_BACK_TRIGGERED --> VENUE_SELL_BACK_COMPLETED --> VENUE_SELL_BACK_POSTING_TRIGGERED --> VENUE_SELL_BACK_POSTING_COMPLETED
    VENUE_SELL_BACK_FAILED
    VENUE_SELL_BACK_POSTING_FAILED
    VENUE_RETURN_SHORTFALL_TRIGGERED --> VENUE_RETURN_SHORTFALL_COMPLETED
    VENUE_RETURN_SHORTFALL_FAILED
    VENUE_RETURN_SURPLUS_POSTING_TRIGGERED --> VENUE_RETURN_SURPLUS_POSTING_COMPLETED
    VENUE_RETURN_SURPLUS_POSTING_FAILED
  end
  subgraph ST_REFUNDED["Refunded (final)"]
    REFUND_COMPLETED --> REFUND_POSTING_TRIGGERED --> REFUND_POSTING_COMPLETED
    REFUND_POSTING_FAILED
    VENUE_RETURN_COMPLETED --> VENUE_RETURN_POSTING_TRIGGERED --> VENUE_RETURN_POSTING_COMPLETED
    VENUE_RETURN_POSTING_FAILED
  end

  AWAITING_DEPOSIT --> DEPOSIT_CONFIRMING
  AWAITING_DEPOSIT --> EXPIRED
  EXPIRED --> DEPOSIT_CONFIRMING
  DEPOSIT_SCREENING_COMPLETED --> SWEEP_TRIGGERED
  DEPOSIT_SCREENING_COMPLETED --> DEPOSIT_HELD
  DEPOSIT_SCREENING_COMPLETED --> AWAITING_APPROVAL
  DEPOSIT_HELD --> DEPOSIT_RELEASED
  DEPOSIT_HELD --> DEPOSIT_REFUSED
  DEPOSIT_RELEASED --> SWEEP_TRIGGERED
  AWAITING_APPROVAL --> SWEEP_TRIGGERED
  AWAITING_APPROVAL --> UNAPPROVED_REFUND_TRIGGERED
  DEPOSIT_REFUSED --> REFUND_SCREENING_TRIGGERED
  DEPOSIT_REFUSED --> REFUND_ADDRESS_MISSING
  REFUND_ADDRESS_MISSING --> REFUND_SCREENING_TRIGGERED
  REFUND_ADDRESS_MISSING --> HOLDING_MOVE_TRIGGERED
  HOLDING_POSTING_COMPLETED --> REFUND_SCREENING_TRIGGERED
  REFUND_SCREENING_COMPLETED --> REFUND_TRIGGERED
  REFUND_SCREENING_COMPLETED --> HOLDING_REFUND_TRIGGERED
  REFUND_SCREENING_COMPLETED --> REFUND_UNAVAILABLE
  REFUND_TRIGGERED --> REFUND_COMPLETED
  UNAPPROVED_REFUND_TRIGGERED --> REFUND_COMPLETED
  HOLDING_REFUND_TRIGGERED --> REFUND_COMPLETED
  VENUE_ORDER_COMPLETED --> PAYOUT_TRIGGERED
  VENUE_ORDER_POSTING_COMPLETED --> PAYOUT_TRIGGERED
  PAYOUT_TRIGGERED --> PAYOUT_COMPLETED
  PAYOUT_TRIGGERED --> PAYOUT_FAILED
  PAYOUT_FAILED --> VENUE_SELL_BACK_TRIGGERED
  VENUE_ORDER_FAILED --> VENUE_SELL_BACK_TRIGGERED
  VENUE_ORDER_FAILED --> VENUE_RETURN_ADDRESS_MISSING
  VENUE_ORDER_FAILED --> REFUND_SCREENING_TRIGGERED
  REFUND_SCREENING_COMPLETED --> VENUE_RETURN_TRIGGERED
  VENUE_RETURN_TRIGGERED --> VENUE_RETURN_COMPLETED
  VENUE_SELL_BACK_POSTING_COMPLETED --> VENUE_RETURN_SHORTFALL_TRIGGERED
  VENUE_SELL_BACK_POSTING_COMPLETED --> VENUE_RETURN_SURPLUS_POSTING_TRIGGERED
  VENUE_SELL_BACK_POSTING_COMPLETED --> REFUND_SCREENING_TRIGGERED
  VENUE_RETURN_SHORTFALL_COMPLETED --> REFUND_SCREENING_TRIGGERED
  VENUE_RETURN_SURPLUS_POSTING_COMPLETED --> REFUND_SCREENING_TRIGGERED

  style ST_FINISHED stroke-width:3px
  style ST_REFUNDED stroke-width:3px
```

## Legend

| Notation | Meaning |
|---|---|
| Box | One Stage, named as in `Exchange.Stage` |
| Group | The Status the Stages inside it map to, as the Guest sees it |
| Arrow | An allowed transition in `Exchange.STATE_MACHINE`. Only the main ones are drawn. |
| Thick border and "(final)" | A final Status (`Status.isFinalState()`): Finished and Refunded only |

## Stage count by Status

| Status | Stages | Count |
|---|---|---|
| Waiting | `AWAITING_DEPOSIT` | 1 |
| Confirming | `DEPOSIT_CONFIRMING` to `DEPOSIT_SCREENING_FAILED` | 8 |
| Verifying | `DEPOSIT_HELD`, `DEPOSIT_RELEASED`, `DEPOSIT_REFUSED` | 3 |
| Awaiting Approval | `AWAITING_APPROVAL` | 1 |
| Exchanging | Sweep, Venue credit, sweep Posting, Venue Order and its Posting | 15 |
| Sending | `PAYOUT_TRIGGERED`, `PAYOUT_FAILED` | 2 |
| Finished | `PAYOUT_COMPLETED` and the payout Posting | 4 |
| Refund Pending | Refund Address missing, refund screening, unapproved refund, holding move and Posting, holding refund, no Refund Address for the return from the Venue | 13 |
| Failed | Refund sent or failed or unavailable, Venue return sent or failed, sell-back, shortfall, surplus | 17 |
| Refunded | Refund and Venue return completed, and their Postings | 8 |
| Expired | `EXPIRED` | 1 |
| **Total** | | **73** |

## Reading the map

- **Stage is ours, Status is the Guest's.** The Stage says exactly what runs and whether it waits on a request, a result or an operator. The Status is the coarse word the status page shows. `exchange.stage` stores the Stage. No column stores the Status; it is computed when read.
- **Finished before the Posting.** `PAYOUT_COMPLETED` is already Finished. The payout Posting that follows does not change what the Guest sees.
- **Failed is not the end.** Failed means the Exchange could not complete and its coins are on the way back. It ends in Refunded once the refund or the return from the Venue completes. Only Finished and Refunded are final.
- **Expired can come back.** An Expired Exchange whose deposit arrives late moves to `DEPOSIT_CONFIRMING`.
- **`*_FAILED` is not the Guest's Failed.** `SWEEP_FAILED` is Exchanging, and `PAYOUT_FAILED` is Sending. A failed Stage waits for a retry or an operator, and the Guest's Status does not change.

## Overlays: the shown Status

`Exchange.status()` puts two overlays on top of the Stage's own Status (`Exchange.ownStatus()`, the `ownStatus` of CONTEXT.md):

1. **Verifying**, if `open_extra_deposits > 0`. The count covers every open Extra deposit of kind `IRREGULAR` and every Cooldown deposit under review.
2. Otherwise **Refund Pending**, if `refund_pending_extra_deposits > 0`. The count covers every Cooldown deposit that waits for a Refund Address or is refunded from the holding wallet and has not settled.
3. Otherwise the Stage's own Status.

Both counts are columns on `exchange`, written with the row whenever an Extra deposit changes (`V23__39_add_exchange_extra_deposits.sql`, `V26__170_add_exchange_extra_deposit_holding.sql`). `exchange_search_view` exposes them, so the Ops search can filter by the shown Status. A change in an overlay alone sends an `ExchangeStatusChangedEvent` too.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
