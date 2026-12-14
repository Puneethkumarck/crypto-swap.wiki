# UC-05 Screen a deposit

**Goal:** have compliance-service screen the confirmed deposit's transaction through Didit and let the Exchange proceed only on a proceed decision; anything else waits for an operator's review.

| | |
|---|---|
| Primary actor | Exchange Workflow (system) |
| Secondary actors | Didit (screening vendor), Operator (review) |
| Trigger | The deposit's Posting is recorded (UC-04, UC-21) |
| Preconditions | The Exchange is in `DEPOSIT_POSTING_COMPLETED`. |
| Specs | [deposit-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-screening/spec.md), [exchange-deposit-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-deposit-screening/spec.md), [compliance-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/compliance-screening/spec.md) |
| ADRs | [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0019](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0019-vendor-failures-answer-503-or-500.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md) |

## Sequence

![UC-05: a deposit is screened and, if held, reviewed by an operator, as 24 numbered steps](img/uc05_screen_a_deposit.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Dashed bar from an outbox or the Result Consumers | An asynchronous message: a Kafka event or a Temporal signal, sent after commit |

| Step | Detail |
|---|---|
| 1, 12, 14, 20, 23 | Temporal Activities |
| 2 | Stage `DEPOSIT_SCREENING_TRIGGERED` and a `DepositScreeningRequest`, reference `exchangeId:DEPOSIT_SCREENING_TRIGGERED`, as an outbox row in the same MySQL transaction; relayed after commit |
| 3 | `ResultWait` with `EXCHANGE_SCREENING_TIMEOUT`, 30 min |
| 4 | Kafka `compliance-deposit-screening-requests`: deposit address, transaction hash, Asset, amount |
| 4, 10 | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). Topic names come from `KAFKA_TOPIC_*`; these are the defaults |
| 5 | `POST /v3/transactions/` through the Didit Adapter, over HTTPS |
| 6 | Unavailable on a timeout, 5xx, 429 or 418 |
| 8 | Clear gives PROCEED; flagged and unavailable give HOLD by default |
| 9 | `DepositScreening` saved in the compliance record and a `DepositScreeningDecision` written, in the same MySQL transaction |
| 10 | Kafka `compliance-deposit-screening-results`, key exchangeId |
| 11 | Temporal signal `depositScreened` with reference and decision |
| 13 | Stage `DEPOSIT_SCREENING_COMPLETED`, on to the drift check (UC-06) |
| 15 | `DEPOSIT_SCREENING_COMPLETED` then `DEPOSIT_HELD`, Status Verifying for `DEPOSIT_SCREENING` |
| 16 | `POST /ops/v1/exchanges/:exchangeId/review-decision` with RELEASE or REFUND and a reason, over HTTP with the operator key |
| 17 | Internal Compliance API: `POST /internal/v1/compliance-records/:exchangeId/review-decisions` over HTTP, recorded before anything else |
| 18 | Stage `DEPOSIT_RELEASED` or `DEPOSIT_REFUSED`, the operator action and a `ReviewSignalEntry` outbox row, in the same MySQL transaction; relayed after commit |
| 19 | Temporal signal `reviewDecided` |
| 21 | On to the drift check (UC-06) |
| 22 | Refund with reason `REVIEW_REFUSED`; the Refund Address is screened again first |
| 24 | Stage `DEPOSIT_SCREENING_FAILED`, delayed; waits for an operator's recovery |

## Narrative

Once the deposit is in the Ledger, an Activity writes `DEPOSIT_SCREENING_TRIGGERED` and a `DepositScreeningRequest` in one transaction. compliance-service screens each reference once. Its Didit Adapter returns only clear, flagged or unavailable; an unavailable vendor is a result, not an error (ADR-0019). The Compliance Policy turns that into proceed, hold or refuse by configuration; for deposits the defaults hold anything not clear. The decision and the compliance record are written together and published through the Compliance Outbox. A `depositScreened` signal brings it to the Workflow. Proceed goes on to the fresh Estimate check before the sweep. The Workflow applies hold and refuse alike: the Exchange shows Verifying and the Workflow waits for an operator. The operator's decision is first recorded in compliance-service over HTTP, so it is on record before the Workflow acts on it (ADR-0014). It is then saved with its audit record in exchange-service (ADR-0026) and reaches the Workflow as a `reviewDecided` signal through the Exchange Outbox.

## Alternate and error flows

- **Redelivered request.** A reference on record for the same deposit publishes nothing again. The same reference for another deposit is refused and dead-lettered after bounded retries.
- **Redelivered decision.** The Workflow applies a decision for the reference it waits on once and ignores the rest.
- **Didit refuses our configuration.** A 401 or 403 is not a result: the consumer fails, retries, and the record ends in the dead-letter topic, which raises an alert. The Exchange times out to an operator.
- **Timeout.** After 30 min with no decision the Exchange stops in `DEPOSIT_SCREENING_FAILED` (recovery in UC-18). An operator's retry repeats the same reference; a late decision is still applied.
- **Refund after review.** The refund path (UC-10) screens the Refund Address again (`exchangeId:REFUND_SCREENING_TRIGGERED:n`) and waits in Refund Pending when there is none.
- **Review not open.** A review decision for an Exchange that is not held answers 409; a replayed decision answers the saved result.

## Postconditions

- Proceed or release: the Exchange is in `DEPOSIT_SCREENING_COMPLETED` or `DEPOSIT_RELEASED` and the Workflow goes on to UC-06.
- Hold or refuse: the Exchange is in `DEPOSIT_HELD` (Verifying) until an operator decides (UC-17); a REFUND outcome moves it to `DEPOSIT_REFUSED` and a refund follows.
- compliance-service keeps the screening result and decision in its compliance record.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`screen`, `runSteps`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ScreeningActivitiesImpl.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java` (`requestScreening`, `applyScreening`, `screeningTimedOut`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/stream/DepositScreeningResultConsumer.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ReviewDecisionService.java`, `ExchangeOperatorCommandHandler.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/domain/screening/DepositScreeningRequestedEventHandler.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/domain/screening/DepositScreeningCommandHandler.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/infrastructure/client/didit/DiditFeignClient.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/application/controller/record/InternalComplianceRecordController.java`
- Business tests: `ExchangeDepositScreeningBusinessTest` (`shouldSweepTheDepositWhenScreeningLetsItProceed`, `shouldAnswerVerifyingWithItsReasonWhenScreeningHoldsTheDeposit`, `shouldApplyARedeliveredDecisionOnce`), `ExchangeReviewBusinessTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
