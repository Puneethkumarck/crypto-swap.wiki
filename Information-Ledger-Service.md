# ledger-service data model

**Reader:** developers, operators and anyone auditing money. **Question:** how does the Ledger store each Posting, and how does it make sure a Posting is applied only once?

The model is the end state after the 3 Flyway migrations in `ledger-service/ledger-service/src/main/resources/db/migration/`. Store: `ledger_service` [Store: MySQL], owned by ledger-service only. It has 4 domain tables, all append-only: no row is ever updated or deleted.

```mermaid
erDiagram
  POSTING ||--|{ POSTING_ENTRY : "balances in"
  POSTING_REFERENCE ||..o| POSTING : "handled as posted"
  POSTING_REFERENCE ||..o| POSTING_REFUSAL : "handled as refused"

  POSTING {
    string id PK
    string public_id UK
    string exchange_id "Exchange ID, nullable"
    string deposit_address "V3, nullable, one of the two set"
    string reference UK "idempotency reference, binary collation"
    string description
    string fingerprint "SHA-256 of the request"
    datetime posted_at
  }
  POSTING_ENTRY {
    string id PK
    string posting_id FK, UK "unique with line"
    int line UK
    string account "one of nine Ledger accounts"
    string side "DEBIT or CREDIT"
    string asset
    decimal amount "greater than 0"
  }
  POSTING_REFUSAL {
    string id PK
    string exchange_id "Exchange ID, nullable"
    string deposit_address "V3, nullable"
    string reference UK
    string fingerprint
    string reason "UNBALANCED or AMOUNT_EXCEEDS_ASSET_DECIMALS"
    datetime refused_at
  }
  POSTING_REFERENCE {
    string reference PK "every reference handled"
    datetime handled_at
  }
```

## Legend

| Notation | Meaning |
|---|---|
| `PK` | Primary key column. |
| `FK` | A foreign key the migration declares (no cascade: rows are never deleted). |
| `FK, UK` | A foreign key that is also part of a unique constraint. |
| `UK` | A unique constraint. The comment names the other column of a composite one. |
| Solid line | A declared foreign key. |
| Dashed line | Same `reference` value, no foreign key. |
| `\|\|--\|{` | One Posting, two or more entries (the request carries 2 to 100). |
| `\|\|..o\|` | One reference, zero or one Posting or refusal, no FK. |

`decimal` is `DECIMAL(38, 18)`: 18 places hold ETH exactly (ADR-0013). `datetime` is `DATETIME(6)`. `reference` uses the binary collation `utf8mb4_0900_bin`, so references compare byte for byte.

## Tables

| Table | Tag |
|---|---|
| `posting` | observed, `V1__19_create_ledger.sql`; `deposit_address` and the check that one of `exchange_id` and `deposit_address` is set from `V3__44_posting_deposit_address.sql` |
| `posting_entry` | observed, `V1__19_create_ledger.sql`; checks `amount > 0` and `side IN ('DEBIT', 'CREDIT')` |
| `posting_refusal` | observed, `V1__19_create_ledger.sql`; changed like `posting` by `V3__44_posting_deposit_address.sql` |
| `posting_reference` | observed, `V1__19_create_ledger.sql` |

### View (derived, not drawn)

| View | Reads | Tag |
|---|---|---|
| `account_balance_view` | `posting_entry` grouped by `account` and `asset`: `SUM(debit) - SUM(credit)` as `debit_minus_credit`. The Internal Ledger API turns this into a balance on each account's normal side. | observed, `V1__19_create_ledger.sql` |

### Infrastructure tables (not drawn)

| Table | Purpose | Tag |
|---|---|---|
| `ledger_service_outbox_record` | Namastack outbox row: `PostingProcessedEvent`, keyed by Exchange ID or Deposit Address | observed, `V2__19_create_outbox_tables.sql` |
| `ledger_service_outbox_instance` | Namastack outbox instances | observed, `V2__19_create_outbox_tables.sql` |
| `ledger_service_outbox_partition` | Namastack outbox partitions | observed, `V2__19_create_outbox_tables.sql` |

ledger-service has no ShedLock table: it runs no scheduled jobs.

## Narrative: one Exchange through the tables

1. **Deposit received.** exchange-service sends a `PostingRequestedEvent` with reference `{exchangeId}:DEPOSIT_POSTING_TRIGGERED`. The Posting Consumer first looks the reference up in `posting` and `posting_refusal`. It finds none.
2. **Posted.** The entries balance per Asset, so one `posting` row and its `posting_entry` lines are written, with a `posting_reference` row in the same transaction. That table's primary key means two concurrent requests with one reference cannot be both posted and refused. For a deposit that is a debit to `CUSTODY` and a credit to `OWED_TO_GUESTS`. `PostingProcessedEvent` goes out with `outcome = POSTED` and the `postingId`.
3. **Redelivered.** The same reference arrives again. The consumer finds it handled and compares `fingerprint`. The same fingerprint is logged as a redelivery and writes nothing. A different one is a reused reference and is rejected (`ReferenceReusedException`).
4. **Refused.** A request whose entries do not balance, or whose amount has more decimals than its Asset allows, becomes one `posting_refusal` row. exchange-service records the refused reference, and an operator's retry is sent under the next numbered reference (`…:2`).
5. **Later Postings.** The sweep, each Venue Order, the payout or refund, and any Write-off follow under their own references. The Exchange's Postings are read back by `exchange_id` through `idx_posting_exchange`.

A Posting for a deposit no Exchange holds names the `deposit_address` and no `exchange_id`. It credits `OWED_TO_UNKNOWN_SENDERS` instead of `OWED_TO_GUESTS`.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
