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

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  actor G as Guest
  participant KEY as Operator Key Filter
  participant OAPI as Ops Console API
  participant CG as Creation Guard
  participant AUD as Operator Audit Trail
  participant WEB as Exchange Form
  participant GAPI as Guest API

  OP->>KEY: POST /ops/v1/creation-pauses/pause, send and receive or neither, reason [HTTP]
  KEY->>OAPI: admitted, operator name as principal
  OAPI->>CG: pause the scope, all pairs or one ordered pair
  alt scope not paused yet
    CG->>AUD: pause and operator action, one transaction
  else already paused
    CG->>CG: keep the first pause's operator, reason and time
  end
  OAPI-->>OP: 204
  G->>WEB: review and create an Exchange of a paused pair
  WEB->>GAPI: POST /v1/guest/exchanges, Idempotency-Key [HTTP]
  GAPI->>CG: is the pair or all pairs paused
  CG-->>GAPI: paused
  GAPI-->>WEB: 409 CSW-EXC-0021, no Estimate, no Deposit Address
  WEB-->>G: new Exchanges of this pair are paused, try again later, entries kept
  OP->>OAPI: GET /ops/v1/creation-pauses [HTTP]
  OAPI-->>OP: paused scopes, all pairs first
  OP->>OAPI: POST /ops/v1/creation-pauses/resume, same scope, reason [HTTP]
  OAPI->>CG: resume that scope only
  CG->>AUD: resume and operator action, one transaction
  OAPI-->>OP: 204
```

| Element | Meaning |
|---|---|
| `actor` | A persona |
| `participant` | A component from the [component map](Context-Component-Map) |
| `[HTTP]` | Ops route from the private network, or a Guest route through the ingress |
| Dashed arrow | An answer |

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
