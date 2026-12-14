# UC-16 Operator views an Exchange

| | |
|---|---|
| Goal | Let an operator find an Exchange and see everything about it: Stage history, deposit, transfers, Venue Orders, extra deposits, Postings, compliance record and the operator actions taken on it. |
| Primary actor | Operator |
| Trigger | A Guest asks support, an alert names an Exchange, or an operator reviews stopped Exchanges. |
| Preconditions | The operator is listed in `OPS_OPERATORS` as name and key hash, and calls from inside the private network. |
| Specs | [ops-console-access](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/ops-console-access/spec.md), [ops-console-exchanges](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/ops-console-exchanges/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md), [ledger-service](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/ledger-service/spec.md), [compliance-review](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/compliance-review/spec.md) |
| ADRs | [ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md), [ADR-0025](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0025-operators-are-admitted-by-a-key-from-configuration.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md) |

## 16.1 Search, view and read the record of an Exchange

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  participant KEY as Operator Key Filter
  participant OAPI as Ops Console API
  participant AGG as Exchange Aggregate
  participant SC as Service Clients
  participant LAPI as Internal Ledger API
  participant CMP as Internal Compliance API
  participant AUD as Operator Audit Trail

  OP->>KEY: any /ops/v1 request, Authorization Bearer key [HTTP, private network]
  alt key hash matches an entry, in constant time
    KEY->>OAPI: admitted, the entry's name is the principal
  else missing or unknown key
    KEY-->>OP: 401, does not say which
  end
  OP->>OAPI: GET /ops/v1/exchanges, filters exchangeId, status, address, transactionHash [HTTP]
  OAPI->>AGG: search view, newest first, a page at a time
  OAPI-->>OP: page of Exchanges, no action secret hash
  OP->>OAPI: GET /ops/v1/exchanges/exchangeId [HTTP]
  OAPI->>AGG: Exchange with Stage history, deposit, transfers, Venue Orders, extra deposits, held Refund Address
  OAPI-->>OP: Exchange view
  OP->>OAPI: GET /ops/v1/exchanges/exchangeId/postings [HTTP]
  OAPI->>SC: read Postings
  SC->>LAPI: GET /internal/v1/exchanges/exchangeId/postings [HTTP /internal]
  LAPI-->>OAPI: Postings, oldest first
  OP->>OAPI: GET /ops/v1/exchanges/exchangeId/compliance-record [HTTP]
  OAPI->>SC: read the compliance record
  SC->>CMP: GET /internal/v1/compliance-records/exchangeId [HTTP /internal]
  CMP-->>OAPI: screenings, review decisions, KYC links
  OP->>OAPI: GET /ops/v1/operator-actions, subjectType EXCHANGE, subject exchangeId [HTTP]
  OAPI->>AUD: actions on the subject, newest first
  AUD-->>OP: operator, action, reason, time
```

| Element | Meaning |
|---|---|
| `actor` | A persona |
| `participant` | A component from the [component map](Context-Component-Map) |
| `[HTTP, private network]` | The ingress does not forward `/ops/v1/**`; operators reach it from inside the network (ADR-0025) |
| `[HTTP /internal]` | Synchronous read from another service (ADR-0017) |
| Dashed arrow | An answer |

**Narrative.** Every Ops Console request passes the Operator Key Filter. It hashes the bearer key and compares it in constant time with the configured hashes. The matched entry's name becomes the operator for everything that follows. A key admits nothing outside `/ops/v1/**`. Searching and viewing read exchange-service's own database. The Postings come from ledger-service and the compliance record from compliance-service, each through a private-network route. Reading changes nothing and records no operator action. The operator audit trail can be read by subject.

## Alternate and error flows

- **Unknown Exchange.** 404 `CSW-EXC-0019`.
- **Page or size out of bounds.** 400 `CSW-EXC-0001`.
- **ledger-service or compliance-service unavailable.** The read is tried at most three times, then answered 503 `CSW-EXC-0020` (ADR-0019). An unknown Exchange is answered 404 without calling them.
- **Search by Verifying or Refund Pending.** Also finds Exchanges under an extra-deposit or cooldown-deposit overlay.
- **Search by hash.** Matches the deposit, sweep, payout, refund, holding move and return from the Venue, ignoring case.

## Postconditions

- Nothing changes. No operator action is recorded.
- No answer carries the action secret, an action token or their hashes. No log line carries the key or the operator's name.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/security/OperatorKeyFilter.java`, `OperatorKeys.java`
- `ledger-service/ledger-service/src/main/java/com/cryptoswap/ledger/application/controller/posting/InternalPostingController.java`
- `.../application/controller/ops/OpsExchangeController.java` (`EXCHANGES`, `EXCHANGE`, `EXCHANGE_POSTINGS`, `EXCHANGE_COMPLIANCE_RECORD`), `OperatorActionController.java`
- `.../domain/exchange/ExchangeQueryHandler.java`, `PostingProvider.java`, `ComplianceRecordProvider.java`
- `.../infrastructure/client/ledger/LedgerServicePostingAdapter.java`, `.../infrastructure/client/compliance/ComplianceServiceRecordAdapter.java`
- `.../domain/operatoraction/OperatorActionQueryHandler.java`
- Business test: `OpsExchangeBusinessTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
