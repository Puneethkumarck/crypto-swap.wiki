# exchange-service data model

**Reader:** developers and operators of exchange-service. **Question:** what does exchange-service store about an Exchange, its deposits and its losses, and how do the rows hang together?

The model is the end state after all 30 Flyway migrations in `exchange-service/exchange-service/src/main/resources/db/migration/`. Each table is tagged `observed` with the migration that created it; later migrations that change it are named too. Store: `exchange_service` [Store: MySQL], owned by exchange-service only.

exchange-service owns 18 domain tables. They fall into five groups:

- **Exchange aggregate:** `exchange` and its children `exchange_stage_history` and `exchange_extra_deposit`.
- **Guest access:** `exchange_action_token`, `exchange_notice` and `exchange_action_link_reissue`.
- **Creation guard:** `exchange_creation_request`, `exchange_creation_attempt`, `exchange_creation_pause` and its history.
- **Operator records:** `exchange_operator_action`.
- **Records beside the Exchange:** Unassigned deposits and Write-offs, each with its history and order tables.

![exchange-service tables: the Exchange aggregate, Guest access, Creation guard, operator actions, Unassigned deposits and Write-offs](img/info_exchange_service.svg)

## Legend

| Notation | Meaning |
|---|---|
| Card | One table; the header names it, the line under it says what a row is |
| Key icon | Primary key (bold) or unique key (`UK`) |
| Coloured `→ TABLE` tag | Foreign key to that table, in that table's colour |
| `?` after a type | Nullable |
| `UK` with "with `column`" | Part of a composite unique constraint with the named columns |
| Text after `·` | What the column holds, or the migration that added it |
| "Primary key: … + …" | A composite primary key: the `→` column and the column with the key icon. Every FK here cascades on delete |
| `json` | A MySQL `JSON` column. It holds a child value of the aggregate, not a separate table |
| "generated" | A `GENERATED ALWAYS ... STORED` column, copied out of a JSON column so it can be indexed |
| Colour | One group: blue for the Exchange aggregate, teal for Guest access, grey for the Creation guard, yellow for operator records, green for Unassigned deposits, red for Write-offs |

### Relationships

| From | To | Cardinality | Kind |
|---|---|---|---|
| `exchange` | `exchange_stage_history` | One or more: records every Stage, a history always has its first entry | Declared FK |
| `exchange` | `exchange_extra_deposit` | Zero or more: holds Extra deposits | Declared FK |
| `exchange` | `exchange_action_token` | Zero or more: issues | Declared FK |
| `exchange` | `exchange_notice` | Zero or more: was sent | Declared FK |
| `exchange` | `exchange_action_link_reissue` | Zero or more: reissued by operator | Declared FK |
| `exchange_creation_request` | `exchange` | Zero or one to zero or one: names `public_id` | By value, no FK |
| `exchange` | `exchange_write_off` | Zero or one to zero or more: names `public_id` | By value, no FK |
| `exchange` | `exchange_operator_action` | Zero or one to zero or more: the subject | By value, no FK |
| `exchange_creation_pause` | `exchange_creation_pause_history` | One or more: records every status | Declared FK |
| `exchange_unassigned_deposit` | `exchange_unassigned_deposit_history` | One or more: records every status | Declared FK |
| `exchange_unassigned_deposit` | `exchange_unassigned_deposit_return_order` | Zero or more: operator asks return | Declared FK |
| `exchange_unassigned_deposit` | `exchange_unassigned_deposit_posting_retry` | Zero or more: operator retries Posting | Declared FK |
| `exchange_unassigned_deposit` | `exchange_write_off` | Zero or one to zero or more: same `deposit_address` | By value, no FK |
| `exchange_write_off` | `exchange_write_off_history` | One or more: records every status | Declared FK |
| `exchange_write_off` | `exchange_write_off_order` | Zero or more: operator approves, rejects, retries | Declared FK |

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
