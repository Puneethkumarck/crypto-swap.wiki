# UC-13 Handle an extra deposit

| | |
|---|---|
| Goal | Keep, post and settle a deposit the Exchange did not take as its own, without disturbing the Exchange's own progress. |
| Primary actor | Extra Deposit Workflow (system). The Operator returns, closes or retries. |
| Trigger | A deposit notification for the Exchange's Deposit Address in another Asset, or a second transfer in its own Asset once its deposit is confirmed. |
| Preconditions | The Deposit Address is still assigned to the Exchange. A transfer in the Exchange's own Asset after it is Finished, Refunded, or Expired with its cooldown started, opens a Cooldown deposit instead (UC-14). |
| Specs | [extra-deposits](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/extra-deposits/spec.md), [custody-transfers](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/custody-transfers/spec.md), [deposit-address-cooldown](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-address-cooldown/spec.md), [write-offs](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/write-offs/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md) |
| ADRs | [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0029](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0029-the-deposit-address-release-asks-for-no-result.md), [ADR-0030](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0030-exchange-workflow-changes-replay-recorded-histories.md) |

## 13.1 Open, post and return an extra deposit

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  participant TRK as Deposit Tracker
  participant RC as Result Consumers
  participant AGG as Exchange Aggregate
  participant OBX as Exchange Outbox
  participant XWF as Extra Deposit Workflow
  participant ACT as Workflow Activities
  participant LED as Posting Consumer
  participant OAPI as Ops Console API
  participant CMP as Internal Compliance API
  participant TX as Transfer Executor
  participant POOL as Deposit Address Pool

  TRK->>RC: DepositNotification, another Asset or a second transfer [Kafka custody.deposit-notifications.v1]
  RC->>AGG: open the record, kind IRREGULAR, Exchange Stage unchanged
  RC->>OBX: ExtraDepositSignalEntry, same transaction
  OBX->>XWF: signal-with-start changed, ID extra-deposit-exchangeId-12hex [Temporal]
  Note over AGG: Exchange reads Verifying, verifyingReason IRREGULAR_DEPOSIT
  XWF->>ACT: next step, once confirmed [Temporal Activity]
  ACT->>LED: PostingRequestedEvent CUSTODY to OWED_TO_GUESTS, ref exchangeId:Xhash:DEPOSIT:1 [Kafka ledger-posting-requests]
  LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
  RC->>XWF: postingResult, routed by the :X segment [Temporal signal]
  XWF->>ACT: applyPosting, record posted [Temporal Activity]
  OP->>OAPI: POST /ops/v1/exchanges/id/extra-deposits/depositId/return, address, reason [HTTP]
  OAPI->>CMP: screen destination, ref exchangeId:RETURN_DESTINATION:X [HTTP /internal]
  OAPI->>OBX: order, RETURN_EXTRA_DEPOSIT action, signal entry, one transaction
  OBX->>XWF: changed [Temporal signal]
  XWF->>ACT: next step [Temporal Activity]
  ACT->>TX: RequestTransferCommand RETURN_DEPOSIT, ref exchangeId:Xhash:RETURN:1 [Kafka custody.transfer-requests.v1]
  TX->>RC: TransferSettledEvent [Kafka custody.transfer-results.v1]
  RC->>XWF: transferResult [Temporal signal]
  XWF->>ACT: applyTransfer, request ref exchangeId:Xhash:RETURNED:1 [Temporal Activity]
  ACT->>LED: PostingRequestedEvent OWED_TO_GUESTS to CUSTODY and NETWORK_FEES [Kafka ledger-posting-requests]
  LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
  RC->>XWF: postingResult [Temporal signal]
  XWF->>ACT: close the record, Verifying lifts [Temporal Activity]
  opt last record closed, address held past the cooldown
    ACT->>POOL: ReleaseDepositAddressCommand, once [Kafka custody.deposit-address-releases.v1]
  end
```

| Element | Meaning |
|---|---|
| `participant` | A component from the [component map](Context-Component-Map) |
| `ACCOUNT_A to ACCOUNT_B` in a Posting | Debit the first account, credit the second |
| `[Temporal]` signal-with-start | Starts the Workflow if it is not running, then delivers the signal (reuse policy: a new run only after a failed one) |
| `Xhash` | `X` plus the first 10 hex of the SHA-256 of the transfer ID; it routes results to this Workflow, not the Exchange's |
| `[Kafka topic]` | Event written through the sender's outbox |
| `opt` | Runs only when its condition holds |

**Narrative.** The deposit consumer opens one record per transfer, in the same transaction as an outbox entry. The outbox relay signal-with-starts the record's own Workflow, so the record always gets one. The Exchange's Stage does not change, but while an `IRREGULAR` record is open the Exchange reads Verifying. Once confirmed, the deposit is posted as owed to the Guest. An operator returns it to an address the operator gives. The address is validated by custody-service and screened before anything is recorded. For BTC and ETH the fee estimate is read in the request and the amount less the fee is sent. The return is posted and the record closes. If the Exchange's cooldown already passed while the record held the address, the last record to close releases it.

## Alternate and error flows

- **Close without a return.** `POST /ops/v1/exchanges/{exchangeId}/extra-deposits/{depositId}/close` closes a posted record with no return in flight (`CLOSE_EXTRA_DEPOSIT`). A record still confirming closes only once the cooldown has passed.
- **Below the minimum returnable amount.** Posted as any other, but opens no Verifying overlay and does not keep the Deposit Address.
- **Timeout or refusal.** Past `EXCHANGE_POSTING_TIMEOUT` or `EXCHANGE_REFUND_TIMEOUT` the Workflow logs at ERROR and keeps waiting. A retry (`.../retry`, `RETRY_EXTRA_DEPOSIT_STEP`) republishes the same reference after a timeout and the next number after a refusal.
- **Failed return.** Any fee it paid is posted under `...:FEE:attempt`, and the record waits for a new return order.
- **Destination refused by screening.** 400 `CSW-EXC-0049`, recorded as `RETURN_DESTINATION_REFUSED`. Nothing else changes.
- **Drop.** Before confirmation the record is dropped and closed. After its Posting, a reversing Posting `...:DROPPED:1` is requested. After a completed return, a pending write-off is recorded (UC-19).
- **Same-Asset transfer after the Exchange is done.** It opens a `COOLDOWN` record and follows UC-14.

## Postconditions

- The record is closed or dropped, and the Ledger shows the deposit owed to the Guest and then returned, or reversed.
- The Exchange's Status is its own again once no record counts as open.
- The Deposit Address is released once, by the last record that held it.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExtraDepositWorkflowImpl.java`, `ExtraDepositActivitiesImpl.java`, `TemporalExtraDepositWorkflowSignals.java` (`signalWithStart`, `WORKFLOW_ID_REUSE_POLICY_ALLOW_DUPLICATE_FAILED_ONLY`)
- `.../domain/exchange/DepositNotifiedHandler.java`, `ExtraDepositStepper.java`, `ExtraDepositResults.java`, `ExtraDepositReturnService.java`
- `.../application/controller/ops/ExtraDepositController.java`
- `.../application/stream/DepositNotificationConsumer.java`, `PostingResultConsumer.java`, `TransferResultConsumer.java`
- Business test: `ExtraDepositBusinessTest` (for example `shouldPostHoldTheAddressReturnAndPostAnotherAssetSentToAnExpiredExchangeThenReleaseTheAddress`, `shouldHoldAFinishedExchangeInVerifyingForASecondDepositAndPublishFinishedOnceItIsReturned`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
