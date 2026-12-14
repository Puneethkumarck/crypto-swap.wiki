# UC-12 Notify the Guest

| | |
|---|---|
| Goal | Tell a Guest who gave an email when their Exchange needs an answer or is finished, and give them a link they can act with, since they have no account. |
| Primary actor | Notifier (system). The Operator reissues an action link on a Guest's request. |
| Trigger | A Status change on `exchange-exchange-status-notifications`, or an operator's reissue order. |
| Preconditions | For a notice, the Exchange was created with an email. For a reissue, the Exchange waits for the Guest: an open approval, or Refund Pending with no Refund Address. |
| Specs | [exchange-status-notifications](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-status-notifications/spec.md), [exchange-notices](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-notices/spec.md), [action-tokens](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/action-tokens/spec.md), [action-link-reissue](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/action-link-reissue/spec.md) |
| ADRs | [ADR-0007](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0007-reaching-guests-without-accounts.md), [ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0028](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0028-email-notices-go-through-postmarks-http-api.md) |

## 12.1 Email notice on a Status change

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant ACT as Workflow Activities
  participant OBX as Exchange Outbox
  participant NTF as Notifier
  participant AGG as Exchange Aggregate
  participant TOK as Action Tokens
  participant PMA as Postmark Adapter
  participant PM as Postmark
  participant WEB as Status Page

  ACT->>OBX: Stage change and ExchangeStatusChangedEvent, one transaction
  OBX->>NTF: ExchangeStatusChangedEvent, keyed by Exchange ID [Kafka exchange-exchange-status-notifications]
  NTF->>AGG: read the Exchange, its email and its own Status
  alt no email, or no notice due, or already recorded
    NTF->>NTF: send nothing, make no token
  else approval needed or Refund Address needed
    NTF->>TOK: new action token, store only its SHA-256 hash
    NTF->>PMA: plain-text notice with link to exchanges/id plus the token in the fragment
    PMA->>PM: POST /email, tracking off [HTTPS]
    PM-->>PMA: message ID, or a recipient refusal
    NTF->>NTF: record the notice SENT or UNDELIVERABLE
  else finished
    NTF->>PMA: plain-text notice with the status page link, no token
    PMA->>PM: POST /email [HTTPS]
    NTF->>NTF: record the notice
  end
  G->>WEB: open the link, the token stands in for the action secret
```

| Element | Meaning |
|---|---|
| `actor` | A persona |
| `participant` | A component from the [component map](Context-Component-Map) or an external system (Postmark) |
| `[Kafka topic]` | Event written through exchange-service's outbox and read on the Notifier's own consumer group |
| `[HTTPS]` | Call to a vendor's API |
| Self-arrow | Work inside the Notifier with no other component |

**Narrative.** Every Status change is written to the outbox in the transaction of the Stage change and sent after commit, keyed by the Exchange ID. The Notifier reads it on a consumer group of its own. It decides from the Exchange's own Status, so an Extra deposit's Verifying overlay does not hide a notice the Exchange's progress calls for. A notice that asks for an answer carries a fresh action token in the link fragment. Only its hash is stored, and it works for `ACTION_TOKEN_LIFETIME`, 7 days by default. Each kind of notice goes at most once per Exchange.

## 12.2 Operator reissues an action link

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  actor OP as Operator
  participant KEY as Operator Key Filter
  participant OAPI as Ops Console API
  participant TOK as Action Tokens
  participant AUD as Operator Audit Trail
  participant PMA as Postmark Adapter
  participant PM as Postmark

  G->>OP: asks support for a new link, proves the deposit is theirs
  OP->>KEY: POST /ops/v1/exchanges/id/action-link, email, reason, Idempotency-Key, Bearer key [HTTP]
  KEY->>OAPI: admitted, operator name as principal
  alt approval not open and no Refund Address wanted
    OAPI-->>OP: 409 CSW-EXC-0034, no token, nothing sent
  else waits for the Guest
    OAPI->>AUD: order and REISSUE_ACTION_LINK action, one transaction
    OAPI->>TOK: new token, purpose OPERATOR_REISSUE, commit its hash
    OAPI->>PMA: email with the link and why it came
    PMA->>PM: POST /email [HTTPS]
    PM-->>PMA: message ID
    OAPI->>OAPI: record outcome SENT
    OAPI-->>OP: 200 SENT, no token, no link
  end
  G->>G: acts with the link while it is valid
```

| Element | Meaning |
|---|---|
| `Bearer key` | The operator key; only its SHA-256 is in configuration (ADR-0025) |
| 409, 200 | HTTP answers to the Operator |

**Narrative.** A Guest who lost the saved link and gave no email asks support. After checking that the deposit is theirs, an operator orders a reissue to an address the operator enters. The order and its operator action commit before any token is made. The token's hash commits before the email is sent. The operator never sees the token, and the address does not become the Exchange's email. A reissue revokes no earlier token and not the action secret.

## Alternate and error flows

- **Postmark unavailable.** The Notifier retries a bounded number of times, then dead-letters and counts `messaging.dlq.messages`. A send whose outcome is unknown is tried again with a new token. For a reissue the answer is 503 `CSW-EXC-0035` and the order keeps no outcome; the same key sends again.
- **Recipient refused** (inactive or suppressed). Recorded as `UNDELIVERABLE` and logged at WARN, not retried.
- **Our configuration refused** (401, or a 422 not about the recipient). Dead-lettered at once for a notice; 500 for a reissue.
- **Same Idempotency-Key, other email or reason.** 422 `CSW-EXC-0018`.
- **Redelivered Status event.** The notice is already recorded, so nothing is sent and no token is made.

## Postconditions

- At most one notice of each kind per Exchange is recorded, with its outcome.
- Every token is stored only as a hash. No log, event or answer carries a token or an email address.
- A reissue is in the operator audit trail as `REISSUE_ACTION_LINK`.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/stream/ExchangeStatusNoticeConsumer.java`
- `.../domain/notice/ExchangeStatusChangedHandler.java`, `NoticeComposer.java`, `ActionLinkReissueService.java`, `ActionLinkReissueCommandHandler.java`
- `.../domain/exchange/ActionTokenGenerator.java`, `ActionTokenRepository.java`
- `.../infrastructure/client/postmark/PostmarkEmailAdapter.java`, `PostmarkClient.java` (`POST /email`)
- `.../application/controller/ops/OpsExchangeController.java` (`EXCHANGE_ACTION_LINK`)
- Business tests: `ExchangeRefundBusinessTest` (notice and reissued link), `ExchangePayoutBusinessTest` (finished notice), both against a Postmark stub
- Integration tests: `ExchangeStatusNoticeConsumerIntegrationTest`, `PostmarkEmailAdapterIntegrationTest`, `ActionLinkReissueControllerIntegrationTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
