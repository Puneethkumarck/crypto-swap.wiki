# exchange-service data model

**Reader:** developers and operators of exchange-service. **Question:** what does exchange-service store about an Exchange, its deposits and its losses, and how do the rows hang together?

The model is the end state after all 30 Flyway migrations in `exchange-service/exchange-service/src/main/resources/db/migration/`. Each table is tagged `observed` with the migration that created it; later migrations that change it are named too. Store: `exchange_service` [Store: MySQL], owned by exchange-service only.

exchange-service owns 18 domain tables. They fall into five groups:

- **Exchange aggregate:** `exchange` and its children `exchange_stage_history` and `exchange_extra_deposit`.
- **Guest access:** `exchange_action_token`, `exchange_notice` and `exchange_action_link_reissue`.
- **Creation guard:** `exchange_creation_request`, `exchange_creation_attempt`, `exchange_creation_pause` and its history.
- **Operator records:** `exchange_operator_action`.
- **Records beside the Exchange:** Unassigned deposits and Write-offs, each with its history and order tables.

```mermaid
erDiagram
  EXCHANGE ||--|{ EXCHANGE_STAGE_HISTORY : "records every Stage"
  EXCHANGE ||--o{ EXCHANGE_EXTRA_DEPOSIT : "holds Extra deposits"
  EXCHANGE ||--o{ EXCHANGE_ACTION_TOKEN : "issues"
  EXCHANGE ||--o{ EXCHANGE_NOTICE : "was sent"
  EXCHANGE ||--o{ EXCHANGE_ACTION_LINK_REISSUE : "reissued by operator"
  EXCHANGE_CREATION_REQUEST |o..o| EXCHANGE : "names public_id, no FK"
  EXCHANGE |o..o{ EXCHANGE_WRITE_OFF : "names public_id, no FK"
  EXCHANGE |o..o{ EXCHANGE_OPERATOR_ACTION : "subject, no FK"
  EXCHANGE_CREATION_PAUSE ||--|{ EXCHANGE_CREATION_PAUSE_HISTORY : "records every status"
  EXCHANGE_UNASSIGNED_DEPOSIT ||--|{ EXCHANGE_UNASSIGNED_DEPOSIT_HISTORY : "records every status"
  EXCHANGE_UNASSIGNED_DEPOSIT ||--o{ EXCHANGE_UNASSIGNED_DEPOSIT_RETURN_ORDER : "operator asks return"
  EXCHANGE_UNASSIGNED_DEPOSIT ||--o{ EXCHANGE_UNASSIGNED_DEPOSIT_POSTING_RETRY : "operator retries Posting"
  EXCHANGE_UNASSIGNED_DEPOSIT |o..o{ EXCHANGE_WRITE_OFF : "same deposit_address, no FK"
  EXCHANGE_WRITE_OFF ||--|{ EXCHANGE_WRITE_OFF_HISTORY : "records every status"
  EXCHANGE_WRITE_OFF ||--o{ EXCHANGE_WRITE_OFF_ORDER : "operator approves rejects retries"

  EXCHANGE {
    string id PK "time-ordered, internal"
    string public_id UK "the Exchange ID"
    string channel UK "unique with idempotency_key"
    string idempotency_key UK "unique with channel"
    string send_asset
    string receive_asset
    string side
    decimal send_amount
    decimal receive_amount "Estimate at creation"
    string recipient_address
    string refund_address "nullable"
    string email "nullable"
    string action_secret_hash "ADR-0009"
    string deposit_address
    datetime deposit_deadline
    datetime created_at
    string stage "copy of last history entry"
    bigint version "optimistic lock"
    json deposit "V2, the Exchange's own deposit"
    json deposit_candidates "V23, unconfirmed same-Asset transfers"
    json sweep "V6"
    json venue_orders "V7, array, one per Venue Order"
    json payout "V8"
    string refund_reason "V9"
    json refund "V9"
    json approval "V12"
    json review "V18"
    json holding_move "V17"
    json venue_return "V20"
    json recovery_orders "V20"
    json refused_postings "V20, refused references"
    json refund_address_orders "V14"
    json held_refund_address_orders "V22"
    string held_refund_address "V20"
    string refund_address_idempotency_key "V11"
    json refund_screening "V28"
    json deposit_address_cooldown "V16"
    string creation_ip_key "V10, HMAC of IP"
    int open_extra_deposits "V23, Verifying overlay count"
    int refund_pending_extra_deposits "V26, Refund Pending overlay count"
    string deposit_transaction_hash "generated from deposit"
    string sweep_transaction_hash "generated"
    string payout_transaction_hash "generated"
    string refund_transaction_hash "generated"
    string holding_move_transaction_hash "generated"
    string venue_return_transaction_hash "generated"
  }
  EXCHANGE_STAGE_HISTORY {
    string exchange_id PK, FK "exchange.id"
    int position PK
    string stage
    datetime changed_at
    string changed_by
    string reason
  }
  EXCHANGE_EXTRA_DEPOSIT {
    string exchange_id PK, FK "exchange.id"
    int position PK
    string public_id UK
    string kind "IRREGULAR or COOLDOWN"
    string transfer_id UK "vendor transfer, unique per Exchange"
    string transaction_hash
    decimal amount
    string asset
    int confirmations
    int required_confirmations
    boolean below_minimum
    boolean result_delayed
    datetime first_seen_at
    datetime dropped_at
    datetime awaiting_address_since
    string status
    string held_on "screening reference"
    json status_history
    json orders
    json review_actions
    json deposit_return
    json holding_move
    json holding_refund
    json refund_screening
  }
  EXCHANGE_CREATION_REQUEST {
    string id PK
    string channel UK "unique with idempotency_key"
    string idempotency_key UK
    string payload_hash
    string exchange_id "Exchange ID, set before the Exchange exists"
  }
  EXCHANGE_CREATION_ATTEMPT {
    string id PK
    string ip_key "HMAC-SHA256 of client IP"
    datetime attempted_at
  }
  EXCHANGE_CREATION_PAUSE {
    string id PK
    string public_id UK
    string scope UK "ALL or a pair such as BTC-ETH"
    string status "PAUSED or RESUMED"
    bigint version
  }
  EXCHANGE_CREATION_PAUSE_HISTORY {
    string creation_pause_id PK, FK
    int position PK
    string status
    datetime changed_at
    string changed_by "operator"
    string reason
  }
  EXCHANGE_OPERATOR_ACTION {
    string id PK
    string public_id UK
    string operator
    string action UK "unique with subject_type, subject, idempotency_key"
    string subject_type UK
    string subject UK "Exchange ID, pair, deposit or write-off ID"
    string idempotency_key UK "V18, nullable"
    string reason
    datetime acted_at
  }
  EXCHANGE_ACTION_TOKEN {
    string id PK
    string exchange_id FK "exchange.id"
    string token_hash UK
    string purpose
    datetime issued_at
  }
  EXCHANGE_NOTICE {
    string exchange_id PK, FK "exchange.id"
    string kind PK
    string outcome "SENT or UNDELIVERABLE"
    string message_id "Postmark message ID"
    datetime recorded_at
  }
  EXCHANGE_ACTION_LINK_REISSUE {
    string exchange_id PK, FK "exchange.id"
    string idempotency_key PK
    string email "address the operator typed"
    string reason
    datetime requested_at
    string outcome
    string message_id
    datetime settled_at
  }
  EXCHANGE_UNASSIGNED_DEPOSIT {
    string id PK
    string public_id UK
    string deposit_key UK "hash of transfer_id and deposit_address"
    string transfer_id UK "unique with deposit_address"
    string deposit_address UK
    string transaction_hash
    string asset
    decimal amount
    int confirmations
    int required_confirmations
    datetime first_seen_at
    datetime dropped_at
    string status
    json deposit_return "latest return"
    bigint version
  }
  EXCHANGE_UNASSIGNED_DEPOSIT_HISTORY {
    string unassigned_deposit_id PK, FK
    int position PK
    string status
    datetime changed_at
    string changed_by
    string reason
  }
  EXCHANGE_UNASSIGNED_DEPOSIT_RETURN_ORDER {
    string unassigned_deposit_id PK, FK
    int position PK
    string idempotency_key UK "unique per deposit"
    string destination_address
    string reason
    string requested_by
  }
  EXCHANGE_UNASSIGNED_DEPOSIT_POSTING_RETRY {
    string unassigned_deposit_id PK, FK
    int position PK
    string idempotency_key UK "unique per deposit"
    string posting "DEPOSIT or RETURN"
    int return_attempt
    string reason
    string requested_by
  }
  EXCHANGE_WRITE_OFF {
    string id PK
    string public_id UK
    string origin UK "what caused the loss"
    string exchange_id "Exchange ID, nullable"
    string deposit_address "nullable, one of the two set"
    string asset
    decimal amount
    string credited_account "Ledger account the coins left"
    string reason
    datetime created_at
    string status
    bigint version
  }
  EXCHANGE_WRITE_OFF_HISTORY {
    string write_off_id PK, FK
    int position PK
    string status
    datetime changed_at
    string changed_by
    string reason
  }
  EXCHANGE_WRITE_OFF_ORDER {
    string write_off_id PK, FK
    int position PK
    string idempotency_key UK "unique per write-off"
    string action "APPROVE, REJECT or RETRY"
    string reason
    string requested_by
  }
```

## Legend

| Notation | Meaning |
|---|---|
| `PK` | Primary key column. Two `PK` lines in one table form a composite key. |
| `FK` | A foreign key the migration declares. Every FK here cascades on delete. |
| `PK, FK` | Part of the primary key and also a foreign key to the parent. |
| `UK` | Part of a unique constraint. The comment names the other columns of a composite one. |
| `json` | A MySQL `JSON` column. It holds a child value of the aggregate, not a separate table. |
| Solid line | A declared foreign key. |
| Dashed line | A reference by value with no foreign key. |
| `\|\|--\|{` | One parent, one or more children. A history always has its first entry. |
| `\|\|--o{` | One parent, zero or more children. |
| `\|o..o{` | Zero or one on the left, zero or more on the right, no FK. |
| "generated" | A `GENERATED ALWAYS ... STORED` column, copied out of a JSON column so it can be indexed. |

Types are simplified: `string` is `CHAR` or `VARCHAR`, `decimal` is `DECIMAL(38, 18)` (ADR-0013: every crypto amount sits beside its Asset), `datetime` is `TIMESTAMP(6)`.

## Tables

| Table | Group | Tag |
|---|---|---|
| `exchange` | Exchange aggregate | observed, `V1__12_create_exchange_and_outbox.sql`; columns added by V2, V4, V6 to V12, V14, V16 to V20, V22, V23, V25, V26, V28; `stage` widened by V30 |
| `exchange_stage_history` | Exchange aggregate | observed, `V1__12_create_exchange_and_outbox.sql`; widened by `V30__209_widen_exchange_stage.sql` |
| `exchange_extra_deposit` | Exchange aggregate | observed, `V23__39_add_exchange_extra_deposits.sql`; V24 (`kind`), V25 (`review_actions`, `held_on`), V26 (holding), V29 (`refund_screening`) |
| `exchange_creation_request` | Creation guard | observed, `V1__12_create_exchange_and_outbox.sql` |
| `exchange_creation_attempt` | Creation guard | observed, `V10__46_creation_limits.sql` |
| `exchange_creation_pause` | Creation guard | observed, `V3__35_creation_pause_and_operator_action.sql` |
| `exchange_creation_pause_history` | Creation guard | observed, `V3__35_creation_pause_and_operator_action.sql` |
| `exchange_operator_action` | Operator records | observed, `V3__35_creation_pause_and_operator_action.sql`; V5 widened `subject_type`, V18 added `idempotency_key` |
| `exchange_action_token` | Guest access | observed, `V13__41_notice_and_action_token.sql` |
| `exchange_notice` | Guest access | observed, `V13__41_notice_and_action_token.sql` |
| `exchange_action_link_reissue` | Guest access | observed, `V15__43_create_exchange_action_link_reissue.sql` |
| `exchange_unassigned_deposit` | Unassigned deposits | observed, `V5__44_unassigned_deposit.sql` |
| `exchange_unassigned_deposit_history` | Unassigned deposits | observed, `V5__44_unassigned_deposit.sql` |
| `exchange_unassigned_deposit_return_order` | Unassigned deposits | observed, `V5__44_unassigned_deposit.sql` |
| `exchange_unassigned_deposit_posting_retry` | Unassigned deposits | observed, `V21__121_unassigned_posting_retry.sql` |
| `exchange_write_off` | Write-offs | observed, `V27__186_add_exchange_write_off.sql` |
| `exchange_write_off_history` | Write-offs | observed, `V27__186_add_exchange_write_off.sql` |
| `exchange_write_off_order` | Write-offs | observed, `V27__186_add_exchange_write_off.sql` |

### Views (derived, not drawn)

| View | Reads | Used by | Tag |
|---|---|---|---|
| `exchange_search_view` | `exchange`, without the action secret hash, email or idempotency key | Ops Console search (E2) | observed, created in V4, last replaced in `V26__170_add_exchange_extra_deposit_holding.sql` |
| `exchange_creation_pause_view` | `exchange_creation_pause` with its latest `PAUSED` history entry | Ops Console list of pauses | observed, `V3__35_creation_pause_and_operator_action.sql` |
| `exchange_unassigned_deposit_view` | `exchange_unassigned_deposit` with when its status last changed | Ops Console list | observed, `V5__44_unassigned_deposit.sql` |
| `exchange_write_off_view` | `exchange_write_off` with when its status last changed and the count of `RETRY` orders | Ops Console list | observed, `V27__186_add_exchange_write_off.sql` |

### Infrastructure tables (not drawn)

| Table | Purpose | Tag |
|---|---|---|
| `exchange_outbox_record` | Namastack outbox row. It carries Kafka events, Workflow starts and signals, and write-off entries, keyed by Exchange ID or Deposit Address (ADR-0014) | observed, `V1__12_create_exchange_and_outbox.sql` |
| `exchange_outbox_instance` | Namastack outbox: live instances and heartbeats | observed, `V1__12_create_exchange_and_outbox.sql` |
| `exchange_outbox_partition` | Namastack outbox: partition to instance assignment | observed, `V1__12_create_exchange_and_outbox.sql` |
| `shedlock` | ShedLock: one replica runs `creationAttemptCleanupTask` at a time | observed, `V10__46_creation_limits.sql` |

### The JSON columns of `exchange`

The Exchange aggregate keeps most of its child values on its own row as JSON. Then the row's `version` settles a race between the Workflow, the Guest and an operator. Each JSON value that asks another service for work holds the idempotency reference it was sent with (see [events.md](Information-Events)).

| Column | Holds | Sent as |
|---|---|---|
| `deposit` | Vendor transfer ID, transaction hash, amount, confirmations, required confirmations | (from `DepositNotification`) |
| `deposit_candidates` | Same-Asset transfers seen while the deposit is unconfirmed | (from `DepositNotification`) |
| `sweep` | Reference, amount, Venue funding address, state, hash, network fee | `RequestTransferCommand` `SWEEP_TO_VENUE` |
| `venue_orders` | Array: number, reference, amount, receive Asset, state, Venue reference, sold, unfilled, tradable, proceeds, fee | `PlaceVenueOrderCommand` |
| `payout` | Reference, amount, Recipient Address, state, Venue reference, hash, network fee, paid out | `WithdrawCommand` |
| `refund` | Reference, amount sent and withheld for fee, Refund Address, state, hash, fee | `RequestTransferCommand` `REFUND` or `REFUND_FROM_HOLDING` |
| `holding_move` | Reference, amount moved and withheld, state, hash, fee | `RequestTransferCommand` `MOVE_TO_HOLDING` |
| `venue_return` | Like `payout`, sent to the Refund Address | `WithdrawCommand` |
| `refund_screening` | Number and reference of the latest screening, address, state, decision | `AddressScreeningRequest` |
| `approval` | Fresh Estimate's receive amount, deadline, Guest's answer and key | none |
| `review` | Operator's key, outcome (`RELEASE` or `REFUND`), time | none (also sent to compliance-service over HTTP) |
| `deposit_address_cooldown` | When the cooldown ends, and the release or the transfer that keeps the address | `ReleaseDepositAddressCommand` |
| `recovery_orders` | Operator's `RETRY` or `RETURN` orders with key, reason and Stage | none |
| `refused_postings` | References ledger-service refused | next numbered `PostingRequestedEvent` |
| `refund_address_orders`, `held_refund_address_orders` | Operator decisions on Refund Addresses, each with its key | none |

## Narrative: one Exchange through the tables

1. **Creation.** A Guest submits the Exchange Form. The Guest API writes `exchange_creation_request` first. That binds the channel and idempotency key to a new Exchange ID and a payload hash, before custody-service is asked for a Deposit Address. The Creation Guard counts the request in `exchange_creation_attempt` under the keyed IP hash. It also checks `exchange_creation_pause` for `ALL` or the pair. Then one `exchange` row is written with `stage = AWAITING_DEPOSIT`, the Deposit Address and the deadline. Its first `exchange_stage_history` entry is written in the same transaction. An outbox row starts the Exchange Workflow.
2. **Deposit.** custody-service reports the deposit. The `deposit` JSON fills in, and `deposit_transaction_hash` is generated from it. The Stage moves to `DEPOSIT_CONFIRMING`, and each move appends to `exchange_stage_history`. A second transfer, or one in another Asset, becomes a row in `exchange_extra_deposit` instead. Then `open_extra_deposits` rises, and the Guest sees Verifying.
3. **Posting and screening.** The Workflow Activities set the Stage to `DEPOSIT_POSTING_TRIGGERED` and write a `PostingRequestedEvent` to the outbox in one transaction. A refused Posting adds its reference to `refused_postings`, so the retry goes out under the next numbered reference. Screening goes the same way. An operator's review of a held deposit fills `review` and adds an `exchange_operator_action` row in the same transaction (ADR-0026).
4. **Conversion.** `sweep`, then each entry of `venue_orders`, then `payout` fill in as the requests go out and the results come back. Each has a generated transaction-hash column for the Ops search.
5. **Notices.** Each Status change goes out on the status topic. The Notifier reads it back and records one `exchange_notice` row per kind (such as `APPROVAL_NEEDED`, `REFUND_ADDRESS_NEEDED`, `FINISHED`). A notice that asks the Guest to act carries an action token, and only the token's hash goes to `exchange_action_token`. An operator who resends the link adds an `exchange_action_link_reissue` row and a new token.
6. **After the end.** Once Finished or Refunded, `deposit_address_cooldown` starts. A same-Asset deposit during the cooldown becomes a `COOLDOWN` row in `exchange_extra_deposit`. A loss found on the way, such as a return shortfall, becomes one `exchange_write_off` row with a unique `origin`. It waits as `PENDING` until an operator's `exchange_write_off_order` approves it (ADR-0031).

A deposit to an address no Exchange holds never touches `exchange`. It becomes an `exchange_unassigned_deposit` row keyed by `deposit_key`, and an operator returns it through `exchange_unassigned_deposit_return_order`.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
