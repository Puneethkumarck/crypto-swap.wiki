# UC-17 Review a held Exchange

| | |
|---|---|
| Goal | Let a compliance operator release or refund an Exchange whose deposit screening held it, keep the decision in compliance-service, and link the KYC documents received. |
| Primary actor | Operator |
| Trigger | compliance-service's Compliance Policy answers hold (or refuse) for the Exchange's deposit, and the Exchange stops in `DEPOSIT_HELD`, Status Verifying. |
| Preconditions | The deposit was posted and screened (UC-05). The Workflow waits for the review with no timeout. |
| Specs | [exchange-review](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-review/spec.md), [compliance-review](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/compliance-review/spec.md), [exchange-deposit-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-deposit-screening/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md), [exchange-refund](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-refund/spec.md) |
| ADRs | [ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0025](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0025-operators-are-admitted-by-a-key-from-configuration.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md) |

## 17.1 Decide the review and link a KYC document

![UC-17: an operator decides the review of a held Exchange and links a KYC document, as 18 numbered steps](img/uc17_review_a_held_exchange.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |

| Step | Detail |
|---|---|
| 1 | `GET /ops/v1/exchanges/{exchangeId}/compliance-record` [HTTP] |
| 2 | `POST /ops/v1/exchanges/{exchangeId}/kyc-documents` with `documentReference` and a reason [HTTP] |
| 3 | `POST /internal/v1/compliance-records/{exchangeId}/kyc-documents` [HTTP /internal]: compliance-service's private-network route (ADR-0017) |
| 6 | `LINK_KYC_DOCUMENT` operator action, recorded after compliance-service answers |
| 7 | `POST /ops/v1/exchanges/{exchangeId}/review-decision`, `RELEASE` or `REFUND`, reason, Idempotency-Key [HTTP] |
| 8 | `POST /internal/v1/compliance-records/{exchangeId}/review-decisions` [HTTP /internal] (ADR-0017) |
| 9 | Outcome, operator and key recorded once per key |
| 11–13 | One transaction: the Stage, the `RELEASE_FROM_REVIEW` or `REFUND_FROM_REVIEW` operator action, and the `ReviewSignalEntry` (ADR-0026) |
| 15 | [Temporal signal] `reviewDecided`, sent by the outbox relay after the transaction commits |
| 16–18 | [Temporal Activity] calls |
| 17 | Check the amount against fresh limits, then sweep or Awaiting Approval (UC-06, UC-07) |
| 18 | Refund with reason `REVIEW_REFUSED` (UC-10) |

**Narrative.** A held Exchange reads Verifying and its Workflow waits for a review with no timeout. The operator reads the compliance record and may link KYC document references, which compliance-service stores; the document itself is not sent. The review decision is recorded in compliance-service first. Only after its answer does exchange-service change the Exchange. It writes the Stage, the operator action and the Workflow signal in one transaction (ADR-0026). The Workflow then reads the outcome from the Exchange record. A release goes on as after a clear screening. A refund refunds the deposit, reading Failed while it is sent, or waits in Refund Pending with no Refund Address.

## Alternate and error flows

- **compliance-service unreachable or 5xx.** 503 and the Exchange is unchanged. The operator sends the same request again.
- **Decision recorded in compliance-service but not applied** (the request failed between the two). The same key replays it: compliance-service answers the decision on record and exchange-service applies it.
- **Same key, other outcome or reason.** 422 `CSW-EXC-0018` (exchange-service) or `CSW-CMP-0008` (compliance-service).
- **Exchange not in `DEPOSIT_HELD`.** 409 `CSW-EXC-0036`; compliance-service is not called and nothing changes.
- **No Status change.** `DEPOSIT_RELEASED` and `DEPOSIT_REFUSED` both read Verifying, so the decision itself publishes no Status change.
- **Signal before the Workflow waits.** Applied when it does. A second signal changes nothing.
- **Operator gives a Refund Address while held.** Accepted in `DEPOSIT_HELD`, `DEPOSIT_RELEASED` and `DEPOSIT_REFUSED`; the refund after a refund decision goes to it.
- **KYC link exception.** It is the one operator action recorded after its change, since the change is in compliance-service.

## Postconditions

- compliance-service holds the decision and any KYC links in the Exchange's compliance record.
- The operator audit trail holds the action under subject type `EXCHANGE`.
- The Exchange has gone on to the sweep or the refund. The guest read names `REVIEW_REFUSED` after a refund, and no screening vendor, result or operator.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/controller/ops/OpsExchangeController.java` (`EXCHANGE_REVIEW_DECISION`, `EXCHANGE_KYC_DOCUMENTS`)
- `.../domain/exchange/ReviewDecisionService.java`, `KycDocumentService.java`, `ComplianceReviewRecorder.java`, `ExchangeOperatorCommandHandler.java`
- `.../infrastructure/client/compliance/ComplianceServiceReviewAdapter.java`
- `.../infrastructure/workflow/ExchangeWorkflowImpl.java` (`runSteps`: `Workflow.await(() -> reviewDecided)`), `ReviewSignalEntry.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/application/controller/record/InternalComplianceRecordController.java`, `.../domain/review/`
- Business test: `ExchangeReviewBusinessTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
