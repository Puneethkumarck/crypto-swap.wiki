# UC-14 Refund a cooldown deposit

| | |
|---|---|
| Goal | Refund a Cooldown deposit (coins in the Exchange's own Asset sent after it is done) to the Refund Address on file, once the deposit and the address are screened, and keep the Deposit Address until it settles. |
| Primary actor | Extra Deposit Workflow (system). The Guest gives a Refund Address; the Operator decides a held deposit or a held address. |
| Trigger | A deposit notification in the Exchange's own Asset once its own Status is Finished or Refunded, or Expired with its cooldown started. |
| Preconditions | The Deposit Address has not been released yet. The amount is not below the Asset's minimum returnable amount. |
| Specs | [extra-deposits](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/extra-deposits/spec.md), [refund-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/refund-screening/spec.md), [cooldown-deposit-review](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/cooldown-deposit-review/spec.md), [cooldown-deposit-refund-pending](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/cooldown-deposit-refund-pending/spec.md), [unclaimed-funds](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/unclaimed-funds/spec.md), [compliance-review](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/compliance-review/spec.md), [deposit-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-screening/spec.md) |
| ADRs | [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0029](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0029-the-deposit-address-release-asks-for-no-result.md) |

Three diagrams: the screened refund to an address on file, the review of a held deposit, and the wait in Refund Pending with the holding move and a later claim.

## 14.1 Screen and refund to the Refund Address on file

```mermaid
sequenceDiagram
  autonumber
  participant TRK as Deposit Tracker
  participant RC as Result Consumers
  participant AGG as Exchange Aggregate
  participant XWF as Extra Deposit Workflow
  participant ACT as Workflow Activities
  participant LED as Posting Consumer
  participant SCR as Screening Consumers
  participant CAPI as Internal Custody API
  participant TX as Transfer Executor
  participant POOL as Deposit Address Pool

  TRK->>RC: DepositNotification, own Asset, Exchange done [Kafka custody.deposit-notifications.v1]
  RC->>AGG: open the record, kind COOLDOWN, Exchange Status unchanged
  RC->>XWF: signal-with-start, through the outbox [Temporal]
  XWF->>ACT: post once confirmed, ref exchangeId:Xhash:DEPOSIT:1 [Temporal Activity]
  ACT->>LED: PostingRequestedEvent CUSTODY to OWED_TO_GUESTS [Kafka ledger-posting-requests]
  LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
  RC->>XWF: postingResult [Temporal signal]
  XWF->>ACT: request deposit screening [Temporal Activity]
  ACT->>SCR: DepositScreeningRequest, ref exchangeId:Xhash:SCREENING:1 [Kafka compliance-deposit-screening-requests]
  SCR->>RC: DepositScreeningDecision PROCEED [Kafka compliance-deposit-screening-results]
  RC->>XWF: screeningResult [Temporal signal]
  XWF->>ACT: screen the Refund Address on file [Temporal Activity]
  ACT->>SCR: AddressScreeningRequest, ref exchangeId:Xhash:ADDRESS:1 [Kafka compliance-address-screening-requests]
  SCR->>RC: AddressScreeningDecision PROCEED [Kafka compliance-address-screening-results]
  RC->>XWF: screeningResult [Temporal signal]
  XWF->>ACT: apply proceed [Temporal Activity]
  opt BTC or ETH
    ACT->>CAPI: GET /internal/v1/network-fees/asset [HTTP /internal]
  end
  ACT->>TX: RequestTransferCommand RETURN_DEPOSIT, ref exchangeId:Xhash:RETURN:1 [Kafka custody.transfer-requests.v1]
  TX->>RC: TransferSettledEvent [Kafka custody.transfer-results.v1]
  RC->>XWF: transferResult [Temporal signal]
  XWF->>ACT: request return Posting, ref exchangeId:Xhash:RETURNED:1 [Temporal Activity]
  ACT->>LED: PostingRequestedEvent [Kafka ledger-posting-requests]
  LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
  RC->>XWF: postingResult, record settled, cooldown restarts [Temporal signal]
  Note over XWF: sleeps until the moved cooldown close time
  XWF->>POOL: ReleaseDepositAddressCommand via Activity and outbox, once [Kafka custody.deposit-address-releases.v1]
```

| Element | Meaning |
|---|---|
| `participant` | A component from the [component map](Context-Component-Map) |
| `ACCOUNT_A to ACCOUNT_B` in a Posting | Debit the first account, credit the second |
| `Xhash` | `X` plus the first 10 hex of the SHA-256 of the transfer ID; results with it go to this Workflow |
| `screeningResult` | One signal for both the deposit screening and the Refund Address screening |
| `opt` | BTC and ETH pay their fee in themselves, so the refund sends the amount less the fee estimate |

**Narrative.** A Cooldown deposit is posted and screened like a deposit, with its own Workflow. The Exchange's Status stays Finished, Refunded or Expired. A proceed leads to a fresh screening of the Refund Address on file. A second proceed orders the refund in the same Activity, less the fee for BTC and ETH, whole for USDT and USDC. Once the refund's Posting is recorded, the record is settled and the cooldown's close time moves to now plus `EXCHANGE_DEPOSIT_ADDRESS_COOLDOWN`. The record's Workflow then releases the address, unless the time has moved again or another record still keeps it.

## 14.2 Review of a held cooldown deposit

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  participant OAPI as Ops Console API
  participant CMP as Internal Compliance API
  participant CR as Compliance Review
  participant AUD as Operator Audit Trail
  participant XWF as Extra Deposit Workflow
  participant ACT as Workflow Activities
  participant SCR as Screening Consumers

  Note over XWF: HOLD or REFUSE moved the record to SCREENING_HELD, Exchange reads Verifying DEPOSIT_REVIEW
  OP->>OAPI: POST /ops/v1/exchanges/id/cooldown-deposits/transferId/review-decision, REFUND or KEEP [HTTP]
  opt outcome REFUND
    OAPI->>CMP: GET /internal/v1/compliance-records/exchangeId, latest screening result [HTTP /internal]
  end
  OAPI->>CMP: POST /internal/v1/compliance-records/exchangeId/review-decisions [HTTP /internal]
  CMP->>CR: record outcome, deposit reference, operator, key
  OAPI->>AUD: record change and REFUND_ or KEEP_COOLDOWN_DEPOSIT action, one transaction
  OAPI->>XWF: changed, through the outbox [Temporal signal]
  alt REFUND, screening was UNAVAILABLE
    XWF->>ACT: screen the deposit again [Temporal Activity]
    ACT->>SCR: DepositScreeningRequest, ref exchangeId:Xhash:SCREENING:n [Kafka compliance-deposit-screening-requests]
  else REFUND, vendor answered
    XWF->>ACT: screen the Refund Address, then refund as in 14.1 [Temporal Activity]
  else KEEP
    Note over XWF: KEPT, blocked, report due, address kept
    OP->>OAPI: POST .../cooldown-deposits/transferId/report, time made [HTTP]
  end
```

| Element | Meaning |
|---|---|
| `[HTTP /internal]` | compliance-service's private-network routes (ADR-0017) |
| Re-screen | Also offered on its own: `POST .../cooldown-deposits/{transferId}/re-screen` (`RESCREEN_COOLDOWN_DEPOSIT`) |

**Narrative.** A held deposit puts the Exchange under review, shown as Verifying. The operator decides on the Ops Console. The decision is recorded in compliance-service first, then the record changes with its operator action in one transaction (ADR-0026). When the screening vendor could not answer, a `REFUND` screens the deposit again instead of refunding. A `KEEP` blocks the deposit until a later `REFUND` or a drop, and a report is due until the operator records when it was made.

## 14.3 No Refund Address: wait, holding move and claim

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  actor OP as Operator
  participant GAPI as Guest API
  participant OAPI as Ops Console API
  participant XWF as Extra Deposit Workflow
  participant ACT as Workflow Activities
  participant TX as Transfer Executor
  participant LED as Posting Consumer
  participant RC as Result Consumers

  XWF->>ACT: refund due, no Refund Address on file [Temporal Activity]
  ACT-->>XWF: REFUND_ADDRESS_MISSING, Exchange reads Refund Pending
  Note over XWF: timer at awaitingAddressSince plus EXCHANGE_HOLDING_MOVE_DELAY
  alt Refund Address given before the timer
    G->>GAPI: POST /v1/guest/exchanges/id/refund-address [HTTP]
    GAPI->>XWF: changed, for each waiting record, through the outbox [Temporal signal]
    XWF->>ACT: screen and refund from the Deposit Address as in 14.1 [Temporal Activity]
  else timer fires, amount over twice the fee
    XWF->>ACT: wakeUp, read the fee estimate [Temporal Activity]
    ACT->>TX: RequestTransferCommand MOVE_TO_HOLDING, ref exchangeId:Xhash:HOLD:1 [Kafka custody.transfer-requests.v1]
    TX->>RC: TransferSettledEvent [Kafka custody.transfer-results.v1]
    RC->>XWF: transferResult [Temporal signal]
    XWF->>ACT: HOLDING_MOVE_COMPLETED, request ref exchangeId:Xhash:HELD:1 [Temporal Activity]
    ACT->>LED: PostingRequestedEvent HOLDING_WALLET to CUSTODY [Kafka ledger-posting-requests]
    LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
    RC->>XWF: postingResult, cooldown restarts, address released at its close [Temporal signal]
    G->>GAPI: POST refund-address [HTTP]
    GAPI-->>G: refund state ADDRESS_HELD
    OP->>OAPI: POST /ops/v1/exchanges/id/held-refund-address, RELEASE [HTTP]
    OAPI->>XWF: changed, through the outbox [Temporal signal]
    XWF->>ACT: screen the address, then REFUND_FROM_HOLDING, ref exchangeId:Xhash:CLAIM:1 [Temporal Activity]
    ACT->>TX: RequestTransferCommand REFUND_FROM_HOLDING [Kafka custody.transfer-requests.v1]
    TX->>RC: TransferSettledEvent, then the CLAIMED Posting [Kafka custody.transfer-results.v1]
  end
```

| Element | Meaning |
|---|---|
| `alt` / `else` | Address before the holding move, or the move and a later claim |
| `ADDRESS_HELD` | After any move, a Guest's address waits for an operator's release |

**Narrative.** With no Refund Address on file the record waits, and the Exchange reads Refund Pending on top of its own Status. One Refund Address, from the Guest or an operator, serves every waiting record. After the holding-move delay, 7 days by default, a deposit worth more than twice the fee moves to the holding wallet. Its Posting settles the move, restarts the cooldown and lets the address go at its close. A Guest's address given after the move is held until an operator releases it. Then the address is screened and the refund is sent from the holding wallet.

## Alternate and error flows

- **Screening holds or refuses the deposit.** 14.2.
- **Screening has no decision in time.** Past `EXCHANGE_SCREENING_TIMEOUT` the Workflow logs at ERROR, marks the record delayed and keeps waiting. A retry screens under `SCREENING:{n+1}`.
- **Refund Address not cleared.** `REFUND_SCREENING_FAILED`. Coins stay where they are. An operator retries or gives another address, screened under `ADDRESS:{n+1}`.
- **Fee estimate unreadable, or at least the amount.** `REFUND_UNAVAILABLE` for an operator.
- **Amount no larger than twice the fee at the timer.** Nothing moves, and nothing is refunded.
- **Move fee read or move failed.** `HOLDING_MOVE_FAILED` at ERROR. That record is not told of an address. An operator's retry or address leads to a refund from the Deposit Address.
- **Return or close ordered while coins are moving or held.** 409 `CSW-EXC-0040`.
- **Drop.** A drop before the move reverses the deposit Posting. A drop after a move was requested is recorded on the record (`droppedAt`) with no Posting.

## Postconditions

- The record is settled: refunded and posted, closed, kept with its report recorded, or nothing to refund.
- The Exchange shows its own Status again.
- The cooldown restarted at the settlement and the Deposit Address is released once at its close.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExtraDepositWorkflowImpl.java` (`run`, `waitForAChange`, `releaseAfterTheCooldown`)
- `.../infrastructure/workflow/ExtraDepositActivitiesImpl.java`
- `.../domain/exchange/ExtraDepositStepper.java`, `CooldownDepositReviewService.java`, `ComplianceRecordProvider.java`, `ComplianceReviewRecorder.java`, `HeldRefundAddressService.java`, `RefundAddressService.java`
- `.../application/controller/ops/CooldownDepositController.java`
- `.../application/stream/DepositScreeningResultConsumer.java`, `AddressScreeningResultConsumer.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/application/controller/record/InternalComplianceRecordController.java`
- Business tests: `CooldownDepositReviewBusinessTest`, `CooldownDepositRefundPendingBusinessTest`, `ExtraDepositBusinessTest` (`shouldScreenRefundLessTheFeeAndReleaseAfterTheRestartedCooldownADepositToAnExpiredExchange`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
