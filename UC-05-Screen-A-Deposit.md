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

```mermaid
sequenceDiagram
  autonumber
  actor OPR as Operator
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant OUT as Exchange Outbox
  participant RC as Result Consumers
  participant OPS as Ops Console API
  participant SC as Screening Consumers
  participant POL as Compliance Policy
  participant OAPI as Internal Compliance API
  participant COUT as Compliance Outbox
  participant DI as Didit

  WF->>ACT: requestScreening [Temporal Activity]
  ACT->>OUT: Stage DEPOSIT_SCREENING_TRIGGERED, DepositScreeningRequest reference exchangeId:DEPOSIT_SCREENING_TRIGGERED [outbox row, same MySQL transaction]
  ACT-->>WF: ResultWait with EXCHANGE_SCREENING_TIMEOUT, 30 min
  OUT-->>SC: DepositScreeningRequest deposit address, transaction hash, Asset, amount [Kafka compliance-deposit-screening-requests]
  alt reference already on record
    Note over SC: Same deposit: nothing published again.<br/>Another deposit under it: refused, retried, then the dead-letter topic.
  else a new reference
    SC->>DI: POST /v3/transactions/ through the Didit Adapter [HTTPS]
    DI-->>SC: clear or flagged, or unavailable on a timeout, 5xx, 429 or 418
    SC->>POL: decide with the deposit rules
    POL-->>SC: clear gives PROCEED, flagged and unavailable give HOLD by default
    SC->>COUT: DepositScreening saved in the compliance record, DepositScreeningDecision [same MySQL transaction]
  end
  COUT-->>RC: DepositScreeningDecision key exchangeId [Kafka compliance-deposit-screening-results]
  RC-->>WF: signal depositScreened reference and decision [Temporal]
  alt PROCEED
    WF->>ACT: applyScreening PROCEED
    ACT->>ACT: Stage DEPOSIT_SCREENING_COMPLETED, on to the drift check (UC-06)
  else HOLD or REFUSE
    WF->>ACT: applyScreening
    ACT->>ACT: DEPOSIT_SCREENING_COMPLETED then DEPOSIT_HELD, Status Verifying for DEPOSIT_SCREENING
    OPR->>OPS: POST /ops/v1/exchanges/:exchangeId/review-decision RELEASE or REFUND, reason [HTTP, operator key]
    OPS->>OAPI: POST /internal/v1/compliance-records/:exchangeId/review-decisions, recorded before anything else [HTTP]
    OPS->>OUT: Stage DEPOSIT_RELEASED or DEPOSIT_REFUSED, operator action recorded, ReviewSignalEntry [outbox row, same MySQL transaction]
    OUT-->>WF: signal reviewDecided [Temporal]
    WF->>ACT: reviewOutcome, a read
    alt RELEASE
      ACT-->>WF: RELEASE, on to the drift check (UC-06)
    else REFUND
      ACT-->>WF: REFUND, refund with reason REVIEW_REFUSED, the Refund Address screened again first
    end
  else no decision within 30 min
    WF->>ACT: screeningTimedOut
    ACT->>ACT: Stage DEPOSIT_SCREENING_FAILED, delayed, waits for an operator's recovery
  end
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: Temporal Activity, in-process call or HTTP request |
| `-->>` | Reply, or an asynchronous message: a Kafka event or a Temporal signal |
| `[Kafka topic]` | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). Topic names come from `KAFKA_TOPIC_*` with these defaults. |
| `[outbox row]` | Written in the same MySQL transaction as the change; relayed after commit |
| `:exchangeId` | Path placeholder; Mermaid text cannot hold braces |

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
