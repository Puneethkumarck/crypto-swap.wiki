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

![UC-13.1: an extra deposit is opened, posted, returned and closed, as 23 numbered steps](img/uc13_handle_an_extra_deposit.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Shortened lane names | Ops Console: Ops Console API. Extra Deposit: Extra Deposit Workflow. Address Pool: Deposit Address Pool. Compliance API: Internal Compliance API |
| signal-with-start | Starts the Workflow if it is not running, then delivers the signal (reuse policy: a new run only after a failed one) |
| `Xhash` | `X` plus the first 10 hex of the SHA-256 of the transfer ID; results with it go to this Workflow, not the Exchange's |
| `ACCOUNT_A to ACCOUNT_B` in a Posting | Debit the first account, credit the second |
| Kafka topic in a step | Event written through the sender's outbox |

| Step | Detail |
|---|---|
| 1 | Kafka `custody.deposit-notifications.v1`: another Asset, or a second transfer |
| 2 | Kind `IRREGULAR`; the Exchange's Stage is unchanged |
| 3 | `ExtraDepositSignalEntry` in the same transaction |
| 4 | Temporal signal-with-start `changed`, Workflow ID `extra-deposit-exchangeId-12hex` |
| 5 | Temporal Activity, once the deposit is confirmed |
| 6 | Kafka `ledger-posting-requests`: `CUSTODY to OWED_TO_GUESTS`, reference `exchangeId:Xhash:DEPOSIT:1` |
| 7 | Kafka `ledger-posting-results` |
| 8 | Temporal signal, routed by the `:X` segment |
| 9 | Temporal Activity |
| 10 | `POST /ops/v1/exchanges/{id}/extra-deposits/{depositId}/return` with address and reason (HTTP) |
| 11 | Reference `exchangeId:RETURN_DESTINATION:X` (HTTP /internal) |
| 12 | The order, the `RETURN_EXTRA_DEPOSIT` action and the signal entry in one transaction |
| 13 | Temporal signal |
| 14 | Temporal Activity |
| 15 | Kafka `custody.transfer-requests.v1`, reference `exchangeId:Xhash:RETURN:1` |
| 16 | Kafka `custody.transfer-results.v1` |
| 17 | Temporal signal |
| 18 | Temporal Activity; requests reference `exchangeId:Xhash:RETURNED:1` |
| 19 | Kafka `ledger-posting-requests`: `OWED_TO_GUESTS to CUSTODY and NETWORK_FEES` |
| 20 | Kafka `ledger-posting-results` |
| 21 | Temporal signal |
| 22 | Temporal Activity |
| 23 | Kafka `custody.deposit-address-releases.v1` |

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
