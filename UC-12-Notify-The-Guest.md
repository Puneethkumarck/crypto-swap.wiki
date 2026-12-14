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

![UC-12.1: a Status change becomes an email notice, as 13 numbered steps](img/uc12_notify_the_guest_1.svg)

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
| 1 | The Stage change and `ExchangeStatusChangedEvent` in one transaction |
| 2 | Kafka `exchange-exchange-status-notifications`, keyed by Exchange ID: written through exchange-service's outbox and read on the Notifier's own consumer group |
| 5 | Only the token's SHA-256 hash is stored |
| 6 | Plain-text notice; the link is to `exchanges/{id}` with the token in the fragment |
| 7 | `POST /email` to the Postmark API, tracking off (HTTPS) |
| 10 | Plain-text notice with the status page link, no token |
| 11 | `POST /email` (HTTPS) |
| 13 | The token stands in for the action secret |

**Narrative.** Every Status change is written to the outbox in the transaction of the Stage change and sent after commit, keyed by the Exchange ID. The Notifier reads it on a consumer group of its own. It decides from the Exchange's own Status, so an Extra deposit's Verifying overlay does not hide a notice the Exchange's progress calls for. A notice that asks for an answer carries a fresh action token in the link fragment. Only its hash is stored, and it works for `ACTION_TOKEN_LIFETIME`, 7 days by default. Each kind of notice goes at most once per Exchange.

## 12.2 Operator reissues an action link

![UC-12.2: an operator reissues an action link by email, as 12 numbered steps](img/uc12_notify_the_guest_2.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| `Bearer` key | The operator key; only its SHA-256 is in configuration (ADR-0025) |
| 409, 200 | HTTP answers to the Operator |

| Step | Detail |
|---|---|
| 1 | The Guest asks support for a new link and proves the deposit is theirs |
| 2 | `POST /ops/v1/exchanges/{id}/action-link` with email, reason, `Idempotency-Key` and the `Bearer` operator key (HTTP) |
| 3 | The operator name becomes the principal |
| 4 | 409 `CSW-EXC-0034` |
| 5 | The order and the `REISSUE_ACTION_LINK` action in one transaction |
| 6 | Purpose `OPERATOR_REISSUE` |
| 8 | `POST /email` (HTTPS) |
| 11 | 200 `SENT` |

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
