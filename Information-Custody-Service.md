# custody-service data model

**Reader:** developers and operators of custody-service. **Question:** what does custody-service store about Deposit Addresses, deposits and the transfers it sends through BitGo?

The model is the end state after the 7 Flyway migrations in `custody-service/custody-service/src/main/resources/db/migration/`. Store: `custody_service` [Store: MySQL], owned by custody-service only. It has 6 domain tables in three groups:

- **Deposit Address pool:** `deposit_address_pool` and `deposit_address`.
- **Deposits:** `deposit` and its history.
- **Transfers:** `transfer` and its history.

```mermaid
erDiagram
  DEPOSIT_ADDRESS_POOL ||--o{ DEPOSIT_ADDRESS : "has slots"
  DEPOSIT_ADDRESS |o..o{ DEPOSIT : "address, no FK"
  DEPOSIT ||--|{ DEPOSIT_STATUS_HISTORY : "records every status"
  DEPOSIT |o..o{ TRANSFER : "returned by, no FK"
  TRANSFER ||--|{ TRANSFER_STATUS_HISTORY : "records every status"

  DEPOSIT_ADDRESS_POOL {
    string asset PK "BTC, ETH, USDT_ERC20, USDC_ERC20"
  }
  DEPOSIT_ADDRESS {
    string id PK "internal only, ADR-0020"
    string asset FK
    string address UK "null while reserved"
    string exchange_id UK "Exchange ID holding it, null when free"
    datetime claimed_until "reservation claim"
    datetime issued_at
    datetime assigned_at
    bigint version
  }
  DEPOSIT {
    string id PK
    string public_id UK "V6"
    string transfer_id UK "BitGo transfer ID, unique with address"
    string address UK "Deposit Address"
    string exchange_id "Exchange ID that held the address, null if none"
    string asset
    decimal amount
    string transaction_hash
    int confirmations "last count notified"
    int required_confirmations "V7"
    string status "SEEN or DROPPED"
    datetime first_seen_at
    datetime updated_at
    bigint version
  }
  DEPOSIT_STATUS_HISTORY {
    string deposit_id PK, FK
    int position PK
    string status
    datetime changed_at
    string changed_by
    string reason
  }
  TRANSFER {
    string id PK
    string public_id UK "BitGo sequenceId"
    string idempotency_reference UK "from RequestTransferCommand"
    string purpose "SWEEP_TO_VENUE, REFUND, MOVE_TO_HOLDING, REFUND_FROM_HOLDING, RETURN_DEPOSIT"
    string exchange_id "Exchange ID, null for an unassigned deposit"
    string asset
    decimal amount
    string destination_address
    string deposit_transfer_id "deposit.transfer_id it moves"
    string deposit_address
    string returned_deposit_transfer_id UK "unique with deposit_address"
    string status
    datetime requested_at
    datetime claimed_until "ADR-0022 claim"
    datetime send_attempted_at "ADR-0022"
    string pending_approval_id
    string vendor_transfer_id
    string sent_to_address
    string transaction_hash
    datetime accepted_at "V5"
    datetime overdue_alerted_at "V5"
    int overdue_alert_attempts "V5"
    decimal network_fee
    string network_fee_asset
    string failure_reason
    datetime settled_at
    bigint version
  }
  TRANSFER_STATUS_HISTORY {
    string transfer_id PK, FK "transfer.id"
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
| `FK` | A foreign key the migration declares. History FKs cascade on delete. |
| `PK, FK` | Part of the primary key and also a foreign key to the parent. |
| `UK` | Part of a unique constraint. The comment names the other columns of a composite one. |
| Solid line | A declared foreign key. |
| Dashed line | A match by value with no foreign key. |
| `\|\|--o{` | One parent, zero or more children. |
| `\|\|--\|{` | One parent, one or more children. |
| `\|o..o{` | Zero or one on the left, zero or more on the right, no FK. |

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
