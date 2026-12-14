# UC-20 Pause Exchange creation

| | |
|---|---|
| Goal | Stop new Exchanges for all pairs or one ordered pair during a Venue outage, a custody incident or high volatility, while Exchanges already created carry on. |
| Primary actor | Operator |
| Trigger | An operator decides to pause or resume creation. |
| Preconditions | The operator holds a key listed in `OPS_OPERATORS` (ADR-0025). |
| Specs | [creation-pause](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/creation-pause/spec.md), [exchange-creation](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-creation/spec.md), [exchange-creation-website](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-creation-website/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md), [ops-console-access](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/ops-console-access/spec.md) |
| ADRs | [ADR-0025](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0025-operators-are-admitted-by-a-key-from-configuration.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md) |

## 20.1 Pause, a refused creation, and resume

![UC-20: pause, a refused creation and resume, as 18 numbered steps](img/uc20_pause_exchange_creation.svg)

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
| 1 | `POST /ops/v1/creation-pauses/pause` with send and receive Assets, or neither for all pairs, and a reason [HTTP from the private network] |
| 2 | Every `/ops/v1` request passes the Operator Key Filter (UC-16) |
| 3 | The scope is all pairs or one ordered pair |
| 4, 17 | The pause or resume and its operator action are written in one transaction (ADR-0026) |
| 5 | The first pause's operator, reason and time are kept |
| 8 | `POST /v1/guest/exchanges` with an Idempotency-Key [HTTP through the ingress] |
| 11 | 409 `CSW-EXC-0021`: no Estimate made, no Deposit Address taken |
| 12 | The form says new Exchanges of this pair are paused and to try again later, and keeps the Guest's entries |
| 13 | `GET /ops/v1/creation-pauses` [HTTP] |
| 15 | `POST /ops/v1/creation-pauses/resume` with the same scope and a reason [HTTP] |

**Narrative.** An operator pauses a scope: all pairs, or one ordered pair such as BTC to ETH. The pause and its operator action are written in one transaction (ADR-0026). While a scope is paused, creation is refused with 409 before any Estimate is made, any other service is asked or any Deposit Address is taken. The exchange form keeps the Guest's entries and says to try again later. A replay of a creation that already made its Exchange still answers that Exchange. Exchanges already created carry on as if nothing were paused. Resuming all pairs does not resume a pair paused on its own, and the other way round.

## Alternate and error flows

- **Two operators change one scope at once.** One change is kept with its action. The other is refused with 409 `CSW-EXC-0022` and records nothing.
- **Resume a scope that is not paused.** Changes nothing.
- **Reason missing or too long, or only one of send and receive.** 400, nothing recorded.
- **No key or an unknown key.** 401 from the Operator Key Filter.

## Postconditions

- The paused scopes are listed with operator, reason and time.
- Every pause and resume that changed something is in the operator audit trail.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/controller/ops/CreationPauseController.java`
- `.../domain/creationpause/CreationPauseCommandHandler.java`, `CreationPauseQueryHandler.java`
- `.../domain/exchange/ExchangeCreationService.java` (`creationPauses.isPaused`, `CreationPausedException`)
- `website/src/exchange/` (inline refusal on the form)
- Business test: `CreationPauseBusinessTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
