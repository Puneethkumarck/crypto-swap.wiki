# custody-service data model

**Reader:** developers and operators of custody-service. **Question:** what does custody-service store about Deposit Addresses, deposits and the transfers it sends through BitGo?

The model is the end state after the 7 Flyway migrations in `custody-service/custody-service/src/main/resources/db/migration/`. Store: `custody_service` [Store: MySQL], owned by custody-service only. It has 6 domain tables in three groups:

- **Deposit Address pool:** `deposit_address_pool` and `deposit_address`.
- **Deposits:** `deposit` and its history.
- **Transfers:** `transfer` and its history.

![custody-service tables: DEPOSIT_ADDRESS_POOL, DEPOSIT_ADDRESS, DEPOSIT, TRANSFER and the two status histories](img/info_custody_service.svg)

## Legend

| Notation | Meaning |
|---|---|
| Card | One table; the header names it, the line under it says what a row is |
| Key icon | Primary key (bold) or unique key (`UK`) |
| Coloured `→ TABLE` tag | Foreign key to that table, in that table's colour |
| `?` after a type | Nullable |
| `UK` with "with `column`" | Part of a composite unique constraint with the named column |
| Text after `·` | What the column holds, or the migration that added it |
| "Primary key: … + position" | A composite primary key: the `→` column and `position`, which carries the key icon |
| Colour | One group: teal for the pool, green for deposits, blue for transfers |

### Relationships

| From | To | Cardinality | Kind |
|---|---|---|---|
| `deposit_address_pool` | `deposit_address` | One pool row, zero or more slots | Declared FK on `asset` |
| `deposit_address` | `deposit` | Zero or one slot, zero or more deposits | Same `address`, no FK |
| `deposit` | `deposit_status_history` | One parent, one or more entries | Declared FK, cascades on delete |
| `deposit` | `transfer` | Zero or one deposit, returned by zero or more transfers | `deposit_transfer_id` and `deposit_address`, no FK |
| `transfer` | `transfer_status_history` | One parent, one or more entries | Declared FK to `transfer.id`, cascades on delete |

`transfer_id` means two things here. On `deposit` it is BitGo's transfer ID. On `transfer_status_history` it is the FK to `transfer.id`. `decimal` is `DECIMAL(38, 18)` (ADR-0013). `datetime` is `TIMESTAMP(6)`.

## Tables

| Table | Group | Tag |
|---|---|---|
| `deposit_address_pool` | Pool | observed, `V1__10_create_deposit_address.sql`; four rows seeded by the migration |
| `deposit_address` | Pool | observed, `V1__10_create_deposit_address.sql` |
| `deposit` | Deposits | observed, `V2__17_create_deposit_and_outbox.sql`; `public_id`, `status` from `V6__76_deposit_status.sql`; `required_confirmations` from `V7__176_deposit_required_confirmations.sql` |
| `deposit_status_history` | Deposits | observed, `V6__76_deposit_status.sql` |
| `transfer` | Transfers | observed, `V4__22_create_transfer.sql`; `accepted_at`, overdue columns and longer `status` from `V5__85_transfer_confirmation.sql` |
| `transfer_status_history` | Transfers | observed, `V4__22_create_transfer.sql`; `V5__85_transfer_confirmation.sql` |

### Infrastructure tables (not drawn)

| Table | Purpose | Tag |
|---|---|---|
| `custody_outbox_record` | Namastack outbox row: deposit, dropped and transfer-settled events, keyed by Exchange ID or Deposit Address | observed, `V2__17_create_deposit_and_outbox.sql` |
| `custody_outbox_instance` | Namastack outbox instances | observed, `V2__17_create_deposit_and_outbox.sql` |
| `custody_outbox_partition` | Namastack outbox partitions | observed, `V2__17_create_deposit_and_outbox.sql` |
| `shedlock` | ShedLock for Custody Jobs (webhook reconciliation, overdue-confirmation alert) | observed, `V3__77_create_shedlock.sql` |

### Statuses

| Table | Values | Source |
|---|---|---|
| `deposit_address` | No status column. Reserved: `exchange_id` and `claimed_until` set, no `address`. Held: `address` and `exchange_id` set. Free: `address` set, no `exchange_id`. | V1 comment, ADR-0020 |
| `deposit` | `SEEN`, `DROPPED` | `Deposit.Status` |
| `transfer` | `SEND_TRIGGERED`, `SEND_COMPLETED`, `SEND_FAILED`, `CONFIRMATION_COMPLETED`, `CONFIRMATION_FAILED` | `Transfer.Status` |

## Narrative: one Exchange through the tables

1. **Reservation.** exchange-service asks for a Deposit Address with the new Exchange ID. The pool locks its `deposit_address_pool` row for the Asset. It takes a free `deposit_address` slot or reserves a new one with `claimed_until`, and asks BitGo for an address when needed. The slot then holds the address and the Exchange ID. The unique `exchange_id` means a retried request finds the same slot.
2. **Deposit.** BitGo's webhook is only a hint. The Deposit Tracker fetches the transfer and writes one `deposit` row per credited address, with the Exchange ID that held the address at that moment. It publishes a `DepositNotification` each time `confirmations` rises. If BitGo reports the transfer removed or replaced, the status moves to `DROPPED` in `deposit_status_history`, and a `DepositDroppedNotification` goes out.
3. **Sweep.** exchange-service sends a `RequestTransferCommand` for `SWEEP_TO_VENUE`. The Transfer Executor writes a `transfer` row under the command's `idempotency_reference` before it calls BitGo. It holds the row with `claimed_until`, stamps `send_attempted_at` and sends with `public_id` as BitGo's `sequenceId` (ADR-0022). Each status change goes to `transfer_status_history`. `SEND_COMPLETED` waits for the chain to confirm. `TransferSettledEvent` goes out on `SEND_FAILED`, `CONFIRMATION_COMPLETED` or `CONFIRMATION_FAILED`, never on `SEND_COMPLETED`.
4. **Refund, holding move, return.** These are further `transfer` rows with other purposes. A return of an unassigned deposit has no `exchange_id`. It sets `returned_deposit_transfer_id` with `deposit_address`, and their unique key lets only one return of a deposit be sent.
5. **Cooldown and release.** After the Exchange's cooldown, exchange-service sends `ReleaseDepositAddressCommand`. The slot's `exchange_id` is cleared, and the address is free for a later Exchange.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
