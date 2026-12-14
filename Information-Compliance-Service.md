# compliance-service data model

**Reader:** developers, operators and compliance reviewers. **Question:** what does compliance-service keep as the compliance record of an Exchange?

The model is the end state after the 6 Flyway migrations in `compliance-service/compliance-service/src/main/resources/db/migration/`. Store: `compliance_service` [Store: MySQL], owned by compliance-service only. It has 4 domain tables. Each is a record that is written once and never updated. None declares a foreign key: the tables meet only through the Exchange ID and the screening references.

```mermaid
erDiagram
  DEPOSIT_SCREENING |o..o{ REVIEW_DECISION : "reference = deposit_reference, no FK"
  DEPOSIT_SCREENING }o..o{ ADDRESS_SCREENING : "same exchange_id, no FK"
  REVIEW_DECISION }o..o{ KYC_DOCUMENT : "same exchange_id, no FK"

  ADDRESS_SCREENING {
    string id PK
    string public_id UK
    string exchange_id "Exchange ID, nullable since V6"
    string unassigned_deposit_id "V6, nullable, exactly one subject set"
    string reference "V5, nullable, indexed not unique"
    string asset
    string address "binary collation"
    string result "CLEAR, FLAGGED or UNAVAILABLE"
    string decision "PROCEED, HOLD or REFUSE"
    datetime screened_at
  }
  DEPOSIT_SCREENING {
    string id PK
    string public_id UK
    string exchange_id "Exchange ID"
    string reference UK "idempotency reference"
    string asset
    string deposit_address
    string transaction_hash
    decimal amount
    string result "CLEAR, FLAGGED or UNAVAILABLE"
    string decision "PROCEED, HOLD or REFUSE"
    datetime screened_at
  }
  REVIEW_DECISION {
    string id PK
    string public_id UK
    string exchange_id UK "unique with idempotency_key"
    string idempotency_key UK "operator's key"
    string outcome "RELEASE, REFUND or KEEP"
    string deposit_reference "V4, screening reference of the deposit decided"
    string operator
    datetime decided_at
  }
  KYC_DOCUMENT {
    string id PK
    string public_id UK
    string exchange_id UK "unique with idempotency_key"
    string idempotency_key UK
    string document_reference "where the document is kept"
    string operator
    datetime linked_at
  }
```

## Legend

| Notation | Meaning |
|---|---|
| `PK` | Primary key column. |
| `UK` | Part of a unique constraint. The comment names the other column of a composite one. |
| Dashed line | A match by value. compliance-service declares no foreign keys. |
| `\|o..o{` | Zero or one on the left, zero or more on the right. |
| `}o..o{` | Many to many through a shared value. |

`decimal` is `DECIMAL(38, 18)` (ADR-0013). `datetime` is `DATETIME(6)`. Addresses, hashes, references, keys and operator names use the binary collation `utf8mb4_0900_bin`, because Bitcoin's Base58 addresses are case-sensitive.

## Tables

| Table | Tag |
|---|---|
| `address_screening` | observed, `V1__11_create_address_screening.sql`; `reference` from `V5__183_add_address_screening_reference.sql`; `unassigned_deposit_id` and the one-subject check from `V6__187_address_screening_of_an_unassigned_deposit.sql` |
| `deposit_screening` | observed, `V2__20_create_deposit_screening_and_outbox.sql` |
| `review_decision` | observed, `V3__37_create_review_decision_and_kyc_document.sql`; `deposit_reference` from `V4__169_add_review_decision_deposit_reference.sql` |
| `kyc_document` | observed, `V3__37_create_review_decision_and_kyc_document.sql` |

### Infrastructure tables (not drawn)

| Table | Purpose | Tag |
|---|---|---|
| `compliance_service_outbox_record` | Namastack outbox row: deposit and address screening decisions, keyed by Exchange ID | observed, `V2__20_create_deposit_screening_and_outbox.sql` |
| `compliance_service_outbox_instance` | Namastack outbox instances | observed, `V2__20_create_deposit_screening_and_outbox.sql` |
| `compliance_service_outbox_partition` | Namastack outbox partitions | observed, `V2__20_create_deposit_screening_and_outbox.sql` |

compliance-service has no ShedLock table: it runs no scheduled jobs.

## Narrative: one Exchange through the tables

1. **Addresses at creation.** Before an Exchange is created, exchange-service calls `POST /internal/v1/screenings/recipient-address` for the Recipient Address (reference `{exchangeId}:RECIPIENT_ADDRESS`) and for a Refund Address given at creation (`{exchangeId}:REFUND_ADDRESS:CREATION`). compliance-service asks Didit, applies the Compliance Policy and writes one `address_screening` row per call, with the `result` and the `decision`. Rows from before V5 have no `reference`.
2. **Deposit.** After the deposit is posted, a `DepositScreeningRequest` arrives with reference `{exchangeId}:DEPOSIT_SCREENING_TRIGGERED`. One `deposit_screening` row is written per reference, so a redelivery answers its first decision and screens nothing again. The decision goes back as `DepositScreeningDecision`.
3. **Held deposit.** A `HOLD` puts the Exchange in Verifying. An operator decides on the Ops Console. exchange-service posts the decision to `/internal/v1/compliance-records/{exchangeId}/review-decisions`, which writes one `review_decision` row per operator key. A decision on a Cooldown deposit names the deposit by its screening reference in `deposit_reference`. A linked KYC document is a `kyc_document` row with only a reference to where the document is kept.
4. **Refund Address given later.** A Refund Address the Guest gives on the status page, one an operator puts on file, or a held one an operator releases is screened at once over the same HTTP route. The reference is `{exchangeId}:REFUND_ADDRESS:{G|O|R}{hash}`, where the hash covers the idempotency key and the address.
5. **Before the refund is sent.** The Exchange Workflow screens the Refund Address again through Kafka: an `AddressScreeningRequest` with reference `{exchangeId}:REFUND_SCREENING_TRIGGERED:{N}`. Each new screening takes the next number, so a late answer applies only to the address it screened.
6. **Return destinations.** An operator's return of an Extra deposit screens the typed address under `{exchangeId}:RETURN_DESTINATION:X{hash}`. A return of a deposit no Exchange holds uses `{unassignedDepositId}:RETURN_DESTINATION:U{hash}`, and its row names `unassigned_deposit_id` and no `exchange_id`.

The compliance record that the Ops Console reads (`GET /internal/v1/compliance-records/{exchangeId}`) is all four tables for one Exchange ID.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
