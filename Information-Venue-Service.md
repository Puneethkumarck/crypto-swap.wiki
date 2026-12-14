# venue-service data model

**Reader:** developers and operators of venue-service. **Question:** what does venue-service store about the work it does on the Venue for an Exchange?

The model is the end state after the 4 Flyway migrations in `venue-service/venue-service/src/main/resources/db/migration/`. Store: `venue_service` [Store: MySQL], owned by venue-service only. It has 6 domain tables, three aggregates each with a status history:

- **Deposit watch:** a swept deposit, until the Venue credits it.
- **Venue Order:** one Venue Order placed on the Venue for an Exchange.
- **Withdrawal:** a payout to the Recipient Address, or a return to the Refund Address.

All three are keyed by the `idempotency_reference` exchange-service sent. None has a foreign key to another; they meet only through the Exchange ID.

![venue-service tables: DEPOSIT_WATCH, VENUE_ORDER, VENUE_WITHDRAWAL and their status histories](img/info_venue_service.svg)

## Legend

| Notation | Meaning |
|---|---|
| Card | One table; the header names it, the line under it says what a row is |
| Key icon | Primary key (bold) or unique key (`UK`) |
| Coloured `→ TABLE` tag | Foreign key to that table, in that table's colour |
| `?` after a type | Nullable |
| Text after `·` | What the column holds, or the migration that added it |
| "Primary key: parent ID + position" | A composite primary key: the `→` column and `position`, which carries the key icon |
| Colour | One aggregate: the parent table and its history |

### Relationships

| Parent | Child | Cardinality | Kind |
|---|---|---|---|
| `deposit_watch` | `deposit_watch_status_history` | One parent, one or more children: a history always has its first entry | Declared FK, cascades on delete |
| `venue_order` | `venue_order_status_history` | One parent, one or more children | Declared FK, cascades on delete |
| `venue_withdrawal` | `venue_withdrawal_status_history` | One parent, one or more children | Declared FK, cascades on delete |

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
