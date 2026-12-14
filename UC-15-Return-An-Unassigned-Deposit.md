# UC-15 Return an unassigned deposit

| | |
|---|---|
| Goal | Keep and record coins sent to a Deposit Address that no Exchange holds, and return them to their sender when an operator gives an address. |
| Primary actor | Operator |
| Trigger | custody-service reports a deposit with no Exchange ID: the address is in the pool, free, or released after its cooldown. |
| Preconditions | The deposit reached the confirmations its Asset needs and its Posting is recorded, or its last return failed. |
| Specs | [unassigned-deposits](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/unassigned-deposits/spec.md), [deposit-notification](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-notification/spec.md), [custody-transfers](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/custody-transfers/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md), [write-offs](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/write-offs/spec.md) |
| ADRs | [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0031](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0031-losses-are-written-off-after-an-operator-approves.md) |

## 15.1 Record and return an unassigned deposit

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  participant TRK as Deposit Tracker
  participant RC as Result Consumers
  participant UD as Unassigned Deposits
  participant LED as Posting Consumer
  participant OAPI as Ops Console API
  participant CAPI as Internal Custody API
  participant CMP as Internal Compliance API
  participant AUD as Operator Audit Trail
  participant TX as Transfer Executor
  participant BG as BitGo

  TRK->>RC: DepositNotification, no Exchange ID [Kafka custody.deposit-notifications.v1]
  RC->>UD: keep one record per transfer ID and Deposit Address
  Note over UD: later notifications only raise the confirmations
  UD->>LED: PostingRequestedEvent CUSTODY to OWED_TO_UNKNOWN_SENDERS, keyed by Deposit Address, ref key:DEPOSIT_POSTING_TRIGGERED [Kafka ledger-posting-requests]
  LED->>RC: PostingProcessedEvent, no Exchange ID [Kafka ledger-posting-results]
  RC->>UD: DEPOSIT_POSTING_COMPLETED
  OP->>OAPI: GET /ops/v1/unassigned-deposits [HTTP]
  OP->>OAPI: POST /ops/v1/unassigned-deposits/id/return, address, reason, Idempotency-Key [HTTP]
  OAPI->>CAPI: validate the address for the Asset [HTTP /internal]
  opt BTC or ETH
    OAPI->>CAPI: GET /internal/v1/network-fees/asset [HTTP /internal]
  end
  OAPI->>CMP: screen destination, ref depositId:RETURN_DESTINATION:U [HTTP /internal]
  alt proceed
    OAPI->>UD: RETURN_TRIGGERED
    OAPI->>AUD: RETURN_UNASSIGNED_DEPOSIT action, same transaction
    UD->>TX: RequestTransferCommand RETURN_DEPOSIT, keyed by Deposit Address [Kafka custody.transfer-requests.v1]
    TX->>BG: send from the deposit wallet [HTTPS]
    TX->>RC: TransferSettledEvent, no Exchange ID [Kafka custody.transfer-results.v1]
    RC->>UD: RETURN_COMPLETED, hash and fee
    UD->>LED: PostingRequestedEvent OWED_TO_UNKNOWN_SENDERS to CUSTODY, ref key:RETURN_POSTING_TRIGGERED:1 [Kafka ledger-posting-requests]
    LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
    RC->>UD: RETURN_POSTING_COMPLETED
  else hold or refuse
    OAPI->>AUD: RETURN_DESTINATION_REFUSED action
    OAPI-->>OP: 400, nothing sent
  end
```

| Element | Meaning |
|---|---|
| `participant` | A component from the [component map](Context-Component-Map) |
| `ACCOUNT_A to ACCOUNT_B` in a Posting | Debit the first account, credit the second |
| `key` | 40 hex characters from the transfer ID and the Deposit Address; it stands in for an Exchange ID in references |
| `[Kafka topic]` | Event written through the sender's outbox, keyed by the Deposit Address since there is no Exchange |
| `[HTTP /internal]` | Private-network call (ADR-0017) |

**Narrative.** No Workflow runs for an unassigned deposit. exchange-service's consumers and the Unassigned Deposits domain carry it. A confirmed deposit is posted as owed to its unknown sender. An operator lists unassigned deposits and orders a return to an address they give. The address is validated, screened by compliance-service, and for BTC and ETH the fee estimate is read. Then one transaction moves the deposit to `RETURN_TRIGGERED`, publishes the transfer request and records the operator action. custody-service sends once under a claim, and the result settles the return and its Posting.

## Alternate and error flows

- **Return failed.** `RETURN_FAILED`, with any network fee posted under `key:RETURN_FEE_POSTING_TRIGGERED:attempt`. The deposit is returnable again.
- **Deposit no larger than the fee (BTC, ETH).** The return is refused.
- **Refused Posting.** `POST /ops/v1/unassigned-deposits/{id}/posting-retry` (`RETRY_UNASSIGNED_POSTING`) requests it again under the next numbered reference, rebuilt from the deposit.
- **Same Idempotency-Key, other destination or reason.** 422 `CSW-EXC-0018`. Two returns at once send one request.
- **Drop before confirmation.** `DROPPED`, never posted or returned.
- **Drop after the Posting, before a return.** A mirror Posting `key:DEPOSIT_DROPPED` reverses it.
- **Drop after the return went out.** A pending write-off is recorded against `CUSTODY` (UC-19).
- **Dead letters.** A transfer result that cannot be applied goes to `custody.transfer-results.v1-dlq` and is logged at ERROR.

## Postconditions

- The deposit is returned and posted (`RETURN_POSTING_COMPLETED`), dropped, or waits in a state an operator can act on.
- `OWED_TO_UNKNOWN_SENDERS` holds what such deposits still wait to be returned.
- Every return order is in the operator audit trail under `UNASSIGNED_DEPOSIT`.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/unassigneddeposit/UnassignedDepositNotifiedHandler.java`, `UnassignedDepositPostedHandler.java`, `UnassignedDepositReturnService.java`, `UnassignedDepositReturnSettledHandler.java`, `UnassignedDepositDroppedHandler.java`
- `.../application/controller/ops/UnassignedDepositController.java`
- `.../application/stream/DepositNotificationConsumer.java`, `TransferResultConsumer.java`, `PostingResultConsumer.java`
- `.../infrastructure/client/compliance/ComplianceServiceScreeningAdapter.java` (`screenForUnassignedDeposit`)
- Business test: `UnassignedDepositBusinessTest` (`shouldRecordReturnAndRecordTheReturnOfADepositNoExchangeHeld`, `shouldRefuseAReturnToADestinationScreeningRefusesAndSendNothing`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
