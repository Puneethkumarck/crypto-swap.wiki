# UC-02 Create an Exchange

**Goal:** turn a Guest's reviewed request into an Exchange with a Deposit Address, a running Exchange Workflow and a private link only the Guest's browser holds.

| | |
|---|---|
| Primary actor | Guest |
| Secondary actors | BitGo (address checks and new Deposit Addresses), Didit (address screening) |
| Trigger | The Guest presses Create on the review screen of the Exchange Form |
| Preconditions | The Guest has an Estimate for the pair (UC-01). Creation is not paused for the pair. |
| Specs | [exchange-creation](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-creation/spec.md), [exchange-creation-website](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-creation-website/spec.md), [exchange-form](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-form/spec.md), [address-validation](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/address-validation/spec.md), [creation-limits](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/creation-limits/spec.md), [creation-pause](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/creation-pause/spec.md), [deposit-address-pool](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-address-pool/spec.md), [action-tokens](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/action-tokens/spec.md), [compliance-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/compliance-screening/spec.md), [exchange-workflow](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-workflow/spec.md) |
| ADRs | [ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), [ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md), [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0020](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0020-pool-slot-is-not-an-aggregate-yet.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0027](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0027-creation-limits-key-on-a-keyed-hash-of-an-ingress-set-ip.md) |

## Sequence, part 1: the request is checked

Nothing is stored for an Exchange until every check passes. Only the idempotency binding and the creation attempt are recorded.

![UC-02 part 1: the request is checked, as 21 numbered steps](img/uc02_create_an_exchange_1.svg)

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
| 1 | The Guest reviews the amount, Recipient Address, optional Refund Address and email |
| 2 | `newAttempt` makes the action secret, 32 random bytes, and an `Idempotency-Key` UUID |
| 3 | `POST /v1/guest/exchanges` with `Idempotency-Key`, the body with the action secret; HTTPS, with `X-Client-IP` set by the ingress |
| 4 | The key and the payload hash are bound to a new random Exchange ID |
| 9–10 | The keyed hash of the client IP; 409 for too many attempts or too many open Exchanges |
| 11 | A fresh Estimate within the limits, as in UC-01, over HTTP to venue-service |
| 12 | `POST /internal/v1/address-validations` with the Recipient Address and the receive Asset, over HTTP |
| 13 | `POST /api/v2/:coin/verifyaddress` over HTTPS, after the format checks pass |
| 14 | Invalid is `WRONG_FORMAT` or `NOT_VALID_ON_NETWORK` |
| 15 | `POST /internal/v1/address-validations` with the Refund Address and the send Asset, over HTTP |
| 16 | `POST /internal/v1/screenings/recipient-address`, reference `exchangeId:REFUND_ADDRESS:CREATION`, over HTTP |
| 17 | HOLD or REFUSE fails creation with 400 `CSW-EXC-0048` |
| 18 | `POST /internal/v1/screenings/recipient-address`, reference `exchangeId:RECIPIENT_ADDRESS`, over HTTP |
| 19 | `POST /v3/wallet-screening/` with the address on the receive Asset network, over HTTPS |
| 21 | The decision by the Compliance policy; HOLD or REFUSE fails creation with 400 `CSW-EXC-0017` |

## Sequence, part 2: the Exchange is created and its Workflow started

![UC-02 part 2: the Exchange is created and its Workflow started, as 13 numbered steps](img/uc02_create_an_exchange_2.svg)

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
| 1 | `PUT /internal/v1/exchanges/:exchangeId/deposit-address` on the private network (ADR-0017); the Exchange ID is the idempotency key |
| 3 | A new pool slot is claimed under `claimed_until`, then BitGo `POST /api/v2/:coin/wallet/:walletId/address` |
| 6–7 | custody-service answers 409 `CSW-CUS-0002`; the Guest API answers 409 `CSW-EXC-0029` |
| 8–9 | `createNew` stores the action secret's SHA-256, Stage `AWAITING_DEPOSIT`, deadline now plus 24 h, and writes an `ExchangeWorkflowStart` outbox row in the same transaction (ADR-0024) |
| 11 | The relay starts the Workflow with Workflow ID = Exchange ID; "already started" counts as done |
| 12 | The website keeps the Exchange and action secret in `localStorage`; the private link carries the secret in its fragment |

## Narrative

The browser makes the action secret and the idempotency key (ADR-0012), so a retry never needs the server to return a secret. The Guest API first binds the key and the payload hash to a random Exchange ID. A replay of a created Exchange answers it again; the same key with another payload is refused. The Creation Guard then checks the pause for the pair and the limits for the keyed hash of the IP the ingress set (ADR-0027). A fresh Estimate is made, and custody-service validates the Recipient Address and any Refund Address: format rules first, then BitGo. compliance-service screens the Refund Address, if any, and then the Recipient Address, each under a reference built from the Exchange ID, so a replay repeats the same screening. Only then is a Deposit Address asked for. The Exchange record and a Workflow start entry are written in one transaction; the Exchange Outbox starts the Exchange Workflow after commit (ADR-0024). The answer can therefore reach the Guest before the Workflow runs. The website keeps the secret in local storage and shows the private link, whose fragment no server ever receives.

## Alternate and error flows

- **Malformed request.** A missing field, an action secret that is not 43 to 128 base64url characters, a bad email or a key that is not a UUID: 400 `CSW-EXC-0001`, and no other service is called.
- **Paused pair.** 409, checked before the limits. Open Exchanges carry on.
- **Limits.** Too many attempts from the IP key in the window, or too many Exchanges of that key waiting for a deposit: 409.
- **Estimate refused.** Same Asset, unknown Asset, outside the limits, too many decimals: the UC-01 error, nothing validated or screened.
- **Invalid address.** Recipient: 400 `CSW-EXC-0015`, nothing screened. Refund: 400 `CSW-EXC-0016`.
- **Screening refuses or holds.** Refund Address: 400 `CSW-EXC-0048` and the Recipient Address is not screened. Recipient Address: 400 `CSW-EXC-0017`. Didit unavailable gives unavailable, which the default Recipient Address policy refuses.
- **custody-service or compliance-service unavailable.** Unreachable, timed out, 5xx or vendor down: 503 `CSW-EXC-0020`, the Guest may retry with the same key. A screening call is retried twice in the client first.
- **Pool empty.** 409 `CSW-EXC-0029`; a retry with the same key once a slot is free creates the Exchange.
- **Slow dependencies.** The whole creation answers within 15 s, or 503 `CSW-EXC-0020`.
- **Concurrent duplicate.** Two requests with the same key race; the loser reads the winner's Exchange.
- **Storage refused.** A private window may refuse local storage; the Guest still has the link to save.

## Postconditions

- One Exchange in `AWAITING_DEPOSIT` (Status Waiting) with the channel `web`, the action secret's hash, the Deposit Address and a deadline 24 h ahead.
- custody-service records the Exchange as the holder of the Deposit Address.
- The Exchange Workflow runs under the Exchange ID and waits for a deposit (UC-04).
- The Guest's browser holds the Exchange and its action secret.

## Observed in

- `website/src/exchange/ExchangeFlow.tsx`, `website/src/exchange/creation-secrets.ts`, `website/src/exchange/private-link.ts`, `website/src/exchange/exchange-store.ts`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/controller/guest/GuestExchangeController.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCreationService.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java` (`create`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/stream/OutboxEventPublisher.java`, `ExchangeOutboxHandler.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/TemporalWorkflowStarter.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/client/custody/CustodyServiceAddressAdapter.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/client/compliance/ComplianceServiceScreeningAdapter.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/depositaddress/DepositAddressService.java`, `DepositAddressCommandHandler.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/domain/screening/RecipientAddressScreeningService.java`
- Business tests: `ExchangeCreationBusinessTest` (`shouldCreateAnExchangeTheGuestCanReadBackWithItsWorkflowRunning`, `shouldAnswerAReplayWithTheSameExchange`, `shouldRefuseARecipientAddressScreeningRefusesAndTakeNoDepositAddress`, `shouldGiveTheSameDepositAddressToARetryAfterAFailurePartWay`), `CreationLimitBusinessTest`, `CreationPauseBusinessTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
