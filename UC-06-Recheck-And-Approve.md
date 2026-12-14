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

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant SP as Status Page
  participant GAPI as Guest API
  participant TOK as Action Tokens
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant VAPI as Internal Venue API
  participant OUT as Exchange Outbox
  participant NOT as Notifier

  WF->>ACT: checkAmountReceived [Temporal Activity, at most 10 attempts]
  ACT->>VAPI: GET /internal/v1/quotes send receive, through the Estimator [HTTP]
  VAPI-->>ACT: venue terms
  ACT->>ACT: limits on the amount received, fresh Estimate, expected receive scaled from the original
  alt outside the limits
    ACT-->>WF: OUTSIDE_LIMITS, refund with reason AMOUNT_OUTSIDE_LIMITS
  else fresh Estimate at most 2 percent worse
    ACT-->>WF: WITHIN_LIMITS, request the sweep (UC-07)
  else more than 2 percent worse
    ACT->>OUT: Stage AWAITING_APPROVAL, fresh Estimate, deadline now plus 24 h, Status change [outbox row, same MySQL transaction]
    ACT-->>WF: DRIFTED with the deadline
    OUT-->>NOT: ExchangeStatusChangedEvent Awaiting Approval [Kafka exchange-exchange-status-notifications]
    opt the Guest gave an email
      NOT-->>G: notice with both Estimates and a link with a new action token [HTTPS Postmark API]
    end
    G->>SP: open the private link or the emailed link
    SP->>GAPI: GET /v1/guest/exchanges/:exchangeId [HTTPS]
    GAPI-->>SP: original and fresh Estimate side by side, deadline
    G->>SP: Approve or Decline
    SP->>GAPI: POST /v1/guest/exchanges/:exchangeId/approval answer, action secret, Idempotency-Key [HTTPS]
    GAPI->>TOK: admits the secret or an action token under 7 days old
    GAPI->>OUT: answer saved with its key, ApprovalSignalEntry [outbox row, same MySQL transaction]
    GAPI-->>SP: 200 ExchangeResponse
    OUT-->>WF: signal approvalAnswered [Temporal]
    WF->>ACT: closeApproval, at the answer or when the 24 h timer fires
    alt APPROVED
      ACT-->>WF: APPROVED, request the sweep (UC-07), no second check
    else DECLINED
      ACT-->>WF: DECLINED, refund with reason ESTIMATE_DECLINED
    else no answer by the deadline
      ACT-->>WF: TIMED_OUT recorded, refund with reason APPROVAL_TIMED_OUT
    end
  end
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: Temporal Activity, HTTP request or in-process call |
| `-->>` | Reply, or an asynchronous message: a Kafka event, a Temporal signal or an email |
| `[outbox row]` | Written in the same MySQL transaction as the change; the Exchange Outbox relays it after commit |
| `:exchangeId` | Path placeholder; Mermaid text cannot hold braces |
| 2 percent, 24 h | `EXCHANGE_APPROVAL_THRESHOLD` 0.02 and `EXCHANGE_APPROVAL_TIMEOUT` PT24H, both configuration |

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
