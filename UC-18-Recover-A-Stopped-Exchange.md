# UC-18 Recover a stopped Exchange

| | |
|---|---|
| Goal | Move an Exchange on after a step failed, was refused or waited past its timeout, without ever acting twice and without guessing an outcome. |
| Primary actor | Operator |
| Trigger | A step's wait passes its timeout, or its result is a failure or a refusal. The Exchange stops in that step's `_FAILED` Stage and the Guest sees *taking longer than usual*. |
| Preconditions | The Exchange is in a stop Stage: before the sweep `DEPOSIT_POSTING_FAILED`, `DEPOSIT_SCREENING_FAILED`, `SWEEP_FAILED`, `HOLDING_MOVE_FAILED`, `REFUND_SCREENING_FAILED`, `REFUND_FAILED`, `REFUND_POSTING_FAILED`; after it `VENUE_CREDIT_FAILED`, `SWEEP_POSTING_FAILED`, `VENUE_ORDER_FAILED`, `VENUE_ORDER_POSTING_FAILED`, `PAYOUT_FAILED`, `VENUE_RETURN_FAILED`, or a sell-back or shortfall stop. |
| Specs | [exchange-operator-recovery](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-operator-recovery/spec.md), [exchange-workflow](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-workflow/spec.md), [exchange-payout](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-payout/spec.md), [venue-withdrawals](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-withdrawals/spec.md), [refund-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/refund-screening/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md) |
| ADRs | [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0030](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0030-exchange-workflow-changes-replay-recorded-histories.md) |

The diagram uses the payout as the stopped step. Every other step follows the same shape with its own request topic, result topic and timeout.

## 18.1 Wait timeout, then an operator's retry

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  participant OAPI as Ops Console API
  participant AUD as Operator Audit Trail
  participant OBX as Exchange Outbox
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant WX as Withdrawal Executor
  participant RC as Result Consumers

  WF->>ACT: request payout [Temporal Activity]
  ACT->>WX: WithdrawCommand, ref exchangeId:PAYOUT_TRIGGERED [Kafka venue-withdraw-commands]
  Note over WF: waits up to EXCHANGE_PAYOUT_TIMEOUT
  alt no result in time
    WF->>ACT: payoutTimedOut, PAYOUT_FAILED, stop recorded as a timeout, log at ERROR [Temporal Activity]
  else failed result
    WX->>RC: WithdrawalSettledEvent FAILED [Kafka venue-withdrawal-status-notifications]
    RC->>WF: payoutSettled [Temporal signal]
    WF->>ACT: PAYOUT_FAILED, stop recorded as a failure [Temporal Activity]
  end
  Note over WF: waits with no timeout for a late result or an order
  OP->>OAPI: POST /ops/v1/exchanges/exchangeId/recovery, action RETRY, reason, Idempotency-Key [HTTP]
  alt order not offered here, or an earlier one not carried out
    OAPI-->>OP: 409 CSW-EXC-0037
  else offered
    OAPI->>AUD: order and RETRY_STEP action, one transaction
    OAPI->>OBX: RecoverySignalEntry, same transaction
    OAPI-->>OP: 200 Exchange view
    OBX->>WF: recoveryOrdered [Temporal signal]
    WF->>ACT: carry out the order [Temporal Activity]
    alt stop came from a timeout
      ACT->>WX: same WithdrawCommand, same ref exchangeId:PAYOUT_TRIGGERED [Kafka venue-withdraw-commands]
    else stop came from a failure or refusal
      ACT->>WX: WithdrawCommand rebuilt, ref exchangeId:PAYOUT_TRIGGERED:2 [Kafka venue-withdraw-commands]
    end
    WX->>RC: WithdrawalSettledEvent COMPLETED [Kafka venue-withdrawal-status-notifications]
    RC->>WF: payoutSettled [Temporal signal]
    WF->>ACT: apply the result, then the payout Posting (UC-09) [Temporal Activity]
  end
```

| Element | Meaning |
|---|---|
| `actor` | A persona |
| `participant` | A component from the [component map](Context-Component-Map) |
| Same reference | The request may have landed, so the acting service's idempotency (and its claim, ADR-0022) stops a second send |
| `:2` | The next attempt's reference after a refusal or failure, saved before it is published |
| `[Temporal signal]` | Sent by the outbox relay after the transaction commits |

**Narrative.** Every wait for a result has a timeout. When it passes, the Exchange stops in the step's `_FAILED` Stage, records the cause, and the guest read answers `delayed` true. The Workflow does not end and does not guess. A late result for the current reference is still applied and moves the Exchange on, and an order not yet carried out then lapses. An operator orders a `RETRY`, a `RETURN` or a `REFUND`. The order, its operator action and the Workflow signal commit together. After a timeout the retry republishes the same request under the same reference. After a failure or refusal it rebuilds the request from the Exchange as it is now and sends it under the next number.

## Alternate and error flows

- **Late result.** A result that arrives after the timeout for the current reference is applied as if on time. A late failure is recorded as the cause, with no Stage change.
- **Venue Order retry.** A timed-out order is requested again under its own reference. A failed one is followed by the next order number for the same amount. At the cap, one more order is placed for the tradable remainder.
- **Venue credit retry.** Always the same reference: `VENUE_CREDIT_FAILED` is reached only by a timeout.
- **Payout with nothing to pay out.** Worked out again under the first reference.
- **Refund or return failed.** The retry screens the Refund Address again before sending under the next reference. A retry after a timeout repeats the same send unscreened.
- **`REFUND` order.** Offered in `SWEEP_FAILED` once the sweep failed or was never requested; refunds from custody (UC-10, action `REFUND_FROM_CUSTODY`).
- **`RETURN` order.** Offered after the sweep when no conversion happened, after a part conversion, or after a payout that cannot land; returns from the Venue (UC-10, action `RETURN_FROM_VENUE`).
- **Same key, other action or reason.** 422 `CSW-EXC-0018`. Same key and body: 200 with the Exchange as it is.
- **Closed Workflow.** The signal is dropped and logged at ERROR.

## Postconditions

- The stopped step is requested again exactly once per order, under a reference the acting service has not acted on, or the same one after a timeout.
- The order is in the operator audit trail with its key.
- New Workflow branches replay committed histories (ADR-0030).

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`untilApplied`, `awaitRecovery`, `hasNewRecoveryOrder`, `payOut`)
- `.../infrastructure/workflow/RecoveryActivitiesImpl.java`, `PayoutActivitiesImpl.java`, `RecoverySignalEntry.java`
- `.../application/controller/ops/OpsExchangeController.java` (`EXCHANGE_RECOVERY`)
- `.../domain/exchange/ExchangeOperatorCommandHandler.java`
- `.../application/stream/WithdrawalResultConsumer.java`
- Business test: `RecoveryBusinessTest` (`shouldPayOutUnderTheSecondReferenceOnceAnOperatorRetriesAFailedPayout`, `shouldPostTheDepositUnderTheSecondReferenceOnceAnOperatorRetriesARefusal`, `shouldRefundTheDepositFromCustodyOnceAnOperatorOrdersARefundAfterAFailedSweep`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
