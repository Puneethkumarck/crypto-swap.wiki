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

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  participant OAPI as Ops Console API
  participant CMP as Internal Compliance API
  participant CR as Compliance Review
  participant AGG as Exchange Aggregate
  participant AUD as Operator Audit Trail
  participant OBX as Exchange Outbox
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities

  Note over WF: DEPOSIT_HELD, Status Verifying, waits for reviewDecided
  OP->>OAPI: GET /ops/v1/exchanges/exchangeId/compliance-record [HTTP]
  opt KYC documents received
    OP->>OAPI: POST /ops/v1/exchanges/exchangeId/kyc-documents, documentReference, reason [HTTP]
    OAPI->>CMP: POST /internal/v1/compliance-records/exchangeId/kyc-documents [HTTP /internal]
    CMP->>CR: record the reference, operator, key
    CMP-->>OAPI: 201 link
    OAPI->>AUD: LINK_KYC_DOCUMENT action, after the answer
  end
  OP->>OAPI: POST /ops/v1/exchanges/exchangeId/review-decision, RELEASE or REFUND, reason, Idempotency-Key [HTTP]
  OAPI->>CMP: POST /internal/v1/compliance-records/exchangeId/review-decisions [HTTP /internal]
  CMP->>CR: record outcome, operator, key, once per key
  CMP-->>OAPI: 201 decision
  OAPI->>AGG: DEPOSIT_RELEASED or DEPOSIT_REFUSED
  OAPI->>AUD: RELEASE_FROM_REVIEW or REFUND_FROM_REVIEW action
  OAPI->>OBX: ReviewSignalEntry, same transaction
  OAPI-->>OP: 200 Exchange view
  OBX->>WF: reviewDecided [Temporal signal]
  WF->>ACT: read the outcome from the Exchange record [Temporal Activity]
  alt RELEASE
    WF->>ACT: check the amount against fresh limits, then sweep or Awaiting Approval (UC-06, UC-07) [Temporal Activity]
  else REFUND
    WF->>ACT: refund with reason REVIEW_REFUSED (UC-10) [Temporal Activity]
  end
```

| Element | Meaning |
|---|---|
| `actor` | A persona |
| `participant` | A component from the [component map](Context-Component-Map) |
| `[HTTP /internal]` | compliance-service's private-network routes (ADR-0017) |
| `[Temporal signal]` | Sent by the outbox relay after the transaction commits |
| Dashed arrow | An answer |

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
