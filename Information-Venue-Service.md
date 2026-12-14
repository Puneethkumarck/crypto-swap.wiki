# venue-service data model

**Reader:** developers and operators of venue-service. **Question:** what does venue-service store about the work it does on the Venue for an Exchange?

The model is the end state after the 4 Flyway migrations in `venue-service/venue-service/src/main/resources/db/migration/`. Store: `venue_service` [Store: MySQL], owned by venue-service only. It has 6 domain tables, three aggregates each with a status history:

- **Deposit watch:** a swept deposit, until the Venue credits it.
- **Venue Order:** one Venue Order placed on the Venue for an Exchange.
- **Withdrawal:** a payout to the Recipient Address, or a return to the Refund Address.

All three are keyed by the `idempotency_reference` exchange-service sent. None has a foreign key to another; they meet only through the Exchange ID.

```mermaid
erDiagram
  DEPOSIT_WATCH ||--|{ DEPOSIT_WATCH_STATUS_HISTORY : "records every status"
  VENUE_ORDER ||--|{ VENUE_ORDER_STATUS_HISTORY : "records every status"
  VENUE_WITHDRAWAL ||--|{ VENUE_WITHDRAWAL_STATUS_HISTORY : "records every status"

  DEPOSIT_WATCH {
    string id PK
    string public_id UK
    string exchange_id "Exchange ID, no FK"
    string idempotency_reference UK "from WatchDepositCommand"
    string asset
    string transaction_hash "the sweep's hash"
    string status "WATCHING, CREDITED or FAILED"
    datetime requested_at
    decimal credited_amount
    datetime credited_at
    int failed_checks
    bigint version
  }
  DEPOSIT_WATCH_STATUS_HISTORY {
    string deposit_watch_id PK, FK
    int position PK
    string status
    datetime changed_at
    string changed_by
    string reason
  }
  VENUE_ORDER {
    string id PK
    string public_id UK
    string exchange_id "Exchange ID, no FK"
    string idempotency_reference UK "from PlaceVenueOrderCommand"
    string send_asset
    decimal amount "in send_asset"
    string receive_asset
    string status "PLACE_TRIGGERED, PLACE_COMPLETED or PLACE_FAILED"
    datetime requested_at
    datetime claimed_until "ADR-0022 claim"
    datetime placement_attempted_at
    string venue_order_reference "Binance order ID"
    decimal sold "in send_asset"
    decimal proceeds "in receive_asset"
    decimal venue_fee "in receive_asset"
    decimal tradable_remainder "V4, in send_asset"
    string failure_reason
    datetime settled_at
    bigint version
  }
  VENUE_ORDER_STATUS_HISTORY {
    string venue_order_id PK, FK
    int position PK
    string status
    datetime changed_at
    string changed_by
    string reason
  }
  VENUE_WITHDRAWAL {
    string id PK
    string public_id UK "Binance withdrawOrderId"
    string exchange_id "Exchange ID, no FK"
    string idempotency_reference UK "from WithdrawCommand"
    string asset
    decimal amount
    string address "Recipient or Refund Address"
    string status
    datetime requested_at
    datetime claimed_until "ADR-0022 claim"
    datetime send_attempted_at
    string venue_withdrawal_reference
    string transaction_hash
    decimal fee
    string failure_reason
    int failed_checks
    datetime settled_at
    bigint version
  }
  VENUE_WITHDRAWAL_STATUS_HISTORY {
    string venue_withdrawal_id PK, FK
    int position PK
    string status
    datetime changed_at
    string changed_by
    string reason
  }
```

## Legend

| Notation | Meaning |
|---|---|
| `PK` | Primary key column. Two `PK` lines in one table form a composite key. |
| `FK` | A foreign key the migration declares. It cascades on delete. |
| `PK, FK` | Part of the primary key and also a foreign key to the parent. |
| `UK` | A unique constraint. |
| Solid line | A declared foreign key. |
| `\|\|--\|{` | One parent, one or more children. A history always has its first entry. |

`decimal` is `DECIMAL(38, 18)` (ADR-0013). `datetime` is `TIMESTAMP(6)`. The `status` column on each parent is a copy of its last history entry, kept so the poll jobs can find open rows.

## Tables

| Table | Tag |
|---|---|
| `deposit_watch` | observed, `V1__23_create_deposit_watch_and_outbox.sql` |
| `deposit_watch_status_history` | observed, `V1__23_create_deposit_watch_and_outbox.sql` |
| `venue_order` | observed, `V2__25_create_venue_order.sql`; `tradable_remainder` from `V4__26_add_venue_order_tradable_remainder.sql` |
| `venue_order_status_history` | observed, `V2__25_create_venue_order.sql` |
| `venue_withdrawal` | observed, `V3__27_create_venue_withdrawal.sql` |
| `venue_withdrawal_status_history` | observed, `V3__27_create_venue_withdrawal.sql` |

### Infrastructure tables (not drawn)

| Table | Purpose | Tag |
|---|---|---|
| `venue_outbox_record` | Namastack outbox row: credited and settled events, keyed by Exchange ID | observed, `V1__23_create_deposit_watch_and_outbox.sql` |
| `venue_outbox_instance` | Namastack outbox instances | observed, `V1__23_create_deposit_watch_and_outbox.sql` |
| `venue_outbox_partition` | Namastack outbox partitions | observed, `V1__23_create_deposit_watch_and_outbox.sql` |
| `shedlock` | ShedLock for `DepositCreditPollJob` and `WithdrawalConfirmationPollJob` | observed, `V1__23_create_deposit_watch_and_outbox.sql` |

### Withdrawal statuses

`SEND_TRIGGERED`, `SEND_FAILED`, `CONFIRMATION_TRIGGERED`, `CONFIRMATION_COMPLETED`, `CONFIRMATION_FAILED`, `CONFIRMATION_PARKED` (waits for an operator). Source: `VenueWithdrawalStatus`.

## Narrative: one Exchange through the tables

1. **Credit.** After custody-service sweeps the deposit to the Venue's funding address, exchange-service sends `WatchDepositCommand` with the sweep's transaction hash. venue-service writes one `deposit_watch` row as `WATCHING`. `DepositCreditPollJob` checks Binance's deposit history until the hash is credited. Then it sets `credited_amount`, moves to `CREDITED` and publishes `DepositCreditedEvent`.
2. **Conversion.** For each `PlaceVenueOrderCommand` (number 1, 2 and so on), venue-service writes a `venue_order` row before asking Binance. It holds the row with a claim (ADR-0022). The settled row has `sold`, `proceeds`, `venue_fee` and `tradable_remainder`. The remainder tells exchange-service whether a further Venue Order can sell what is left.
3. **Payout.** `WithdrawCommand` writes a `venue_withdrawal` row with the Recipient Address. Its `public_id` is sent as Binance's `withdrawOrderId`, and a resumed send first looks it up in the withdrawal history. `WithdrawalConfirmationPollJob` follows it to `CONFIRMATION_COMPLETED` and publishes `WithdrawalSettledEvent`.
4. **Return from the Venue.** When the Exchange cannot complete after conversion, a sell-back is another `venue_order` row. The return to the Refund Address is another `venue_withdrawal` row.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
