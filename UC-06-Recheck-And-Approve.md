# UC-06 Re-check the Estimate and approve

**Goal:** before the sweep, make a fresh Estimate on the amount received, and if it is more than 2 percent worse for the Guest than the original, wait up to 24 hours for the Guest to approve or decline.

| | |
|---|---|
| Primary actor | Guest (answers), Exchange Workflow (checks) |
| Secondary actors | Binance via venue-service (venue terms), Postmark (notice email) |
| Trigger | Screening proceeds, or an operator releases a held deposit (UC-05) |
| Preconditions | The Exchange is in `DEPOSIT_SCREENING_COMPLETED` or `DEPOSIT_RELEASED`. |
| Specs | [exchange-approval](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-approval/spec.md), [action-tokens](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/action-tokens/spec.md), [exchange-status-page](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-status-page/spec.md), [exchange-refund](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-refund/spec.md), [guest-estimate](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/guest-estimate/spec.md), [venue-quote](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-quote/spec.md) |
| ADRs | [ADR-0003](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0003-floating-rates-only-in-v1.md), [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md), [ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0028](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0028-email-notices-go-through-postmarks-http-api.md) |

## Sequence

![UC-06: the Estimate is re-checked and, on a drift, the Guest approves or declines, as 23 numbered steps](img/uc06_recheck_and_approve.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Dashed bar from an outbox or the Notifier | An asynchronous message: a Kafka event, a Temporal signal or an email |

| Step | Detail |
|---|---|
| 1 | Temporal Activity, at most 10 attempts |
| 2 | `GET /internal/v1/quotes` with send and receive, through the Estimator, over HTTP |
| 4 | Limits on the amount received, a fresh Estimate, and the expected receive amount scaled from the original |
| 5 | Refund with reason `AMOUNT_OUTSIDE_LIMITS` |
| 6, 8 | "2 percent" is `EXCHANGE_APPROVAL_THRESHOLD` 0.02, configuration |
| 6, 21 | Request the sweep (UC-07); after APPROVED there is no second check |
| 7 | Stage `AWAITING_APPROVAL`, the fresh Estimate, deadline now plus 24 h (`EXCHANGE_APPROVAL_TIMEOUT` PT24H, configuration) and the Status change, as an outbox row in the same MySQL transaction; the Exchange Outbox relays it after commit |
| 9 | `ExchangeStatusChangedEvent` Awaiting Approval on Kafka `exchange-exchange-status-notifications` |
| 10 | Notice with both Estimates and a link with a new action token, over HTTPS to the Postmark API |
| 11 | The private link or the emailed link |
| 12 | `GET /v1/guest/exchanges/:exchangeId` over HTTPS |
| 13 | Original and fresh Estimate side by side, and the deadline |
| 15 | `POST /v1/guest/exchanges/:exchangeId/approval` with the answer, action secret and `Idempotency-Key`, over HTTPS |
| 16 | The action secret, or an action token under 7 days old |
| 17 | The answer saved with its key and an `ApprovalSignalEntry` outbox row, in the same MySQL transaction; relayed after commit |
| 18 | 200 `ExchangeResponse` |
| 19 | Temporal signal `approvalAnswered` |
| 20 | At the answer, or when the 24 h timer fires |
| 22 | Refund with reason `ESTIMATE_DECLINED` |
| 23 | `TIMED_OUT` recorded; refund with reason `APPROVAL_TIMED_OUT` |

## Narrative

Rates float (ADR-0003), so the Estimate the Guest saw can move while the deposit confirms. Before the sweep an Activity reads the pair's venue terms through the Estimator, checks the amount received against the pair's limits and makes a fresh Estimate on it. The expected receive amount is the original Estimate scaled by the amount received over the amount the Guest said they would send. A fresh Estimate more than the threshold below that is a drift. The Activity then moves the Exchange to Awaiting Approval, stores the fresh Estimate and the deadline, and publishes the Status change in one transaction. The Notifier emails a notice with a fresh action token when the Guest gave an email. The Guest answers on the status page with the action secret or that token (ADR-0009). The answer is saved with an outbox entry, and the Exchange Outbox signals the Workflow. The 24-hour wait is a durable Workflow timer (ADR-0005). When it fires, or when the signal arrives, an Activity reads the answer on file, so an answer saved just before the deadline still counts.

## Alternate and error flows

- **Terms unavailable.** The read is retried up to 10 times. A refusal or an unusable answer is not retried. The Exchange then stops in `SWEEP_FAILED` for an operator, with no sweep requested.
- **Wrong credential.** 403 `CSW-EXC-0030`, nothing saved or signalled.
- **No answer wanted.** An answer outside Awaiting Approval, or after another answer was saved, answers 409.
- **Replayed answer.** The same `Idempotency-Key` and answer return the saved result.
- **Refund after a decline or timeout.** The Exchange reads Refund Pending (`UNAPPROVED_REFUND_TRIGGERED`). The Refund Address is screened again first; with none on file it waits in `REFUND_ADDRESS_MISSING` for the Guest to give one (UC-03). The refund to the Refund Address then runs as any refund (UC-10), with no Margin taken.
- **Late deposit.** A deposit that brought an Expired Exchange back is compared with the Estimate made at creation, the same way.
- **Signal to a closed Workflow.** Dropped and logged at ERROR for an operator.

## Postconditions

- Approved or within the threshold: the Workflow requests the sweep (UC-07).
- Declined or timed out: a refund of the deposit is under way, in Refund Pending.
- Outside the limits: a refund is under way, in Failed.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`checkAndSweep`, `checkAmountReceived`, `awaitApproval`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ApprovalActivitiesImpl.java`, `SweepActivitiesImpl.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/AmountReceivedChecker.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ApprovalService.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java` (`awaitApproval`, `answerApproval`, `closeApproval`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/notice/ExchangeStatusChangedHandler.java`, `NoticeComposer.java`
- `exchange-service/exchange-service/src/main/resources/application.yml` (`approval-threshold`, `approval-timeout`)
- Business tests: `ExchangeApprovalBusinessTest` (`shouldWaitForTheGuestsAnswerAndRequestNoTransferWhenTheEstimateDrifted`, `shouldSweepTheDepositOnceTheGuestApprovesWithTheTokenEmailedToThem`, `shouldRefundTheDepositToTheRefundAddressOnceTheGuestDeclines`, `shouldRefuseAnAnswerWithTheWrongActionSecretAndChangeNothing`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
