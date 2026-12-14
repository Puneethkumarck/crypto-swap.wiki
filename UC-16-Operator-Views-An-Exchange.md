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

![UC-16: an operator searches, views and reads the record of an Exchange, as 20 numbered steps](img/uc16_operator_views_an_exchange.svg)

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
| 1 | Any `/ops/v1` request with `Authorization: Bearer` key [HTTP, private network]. The ingress does not forward `/ops/v1/**`; operators reach it from inside the network (ADR-0025) |
| 2 | The key's hash matches a configured entry, compared in constant time; the entry's name is the principal |
| 4 | `GET /ops/v1/exchanges`, filters `exchangeId`, `status`, `address`, `transactionHash` [HTTP] |
| 6 | The page carries no action secret hash |
| 7 | `GET /ops/v1/exchanges/{exchangeId}` [HTTP] |
| 8 | Exchange with Stage history, deposit, transfers, Venue Orders, extra deposits, held Refund Address |
| 10 | `GET /ops/v1/exchanges/{exchangeId}/postings` [HTTP] |
| 12 | `GET /internal/v1/exchanges/{exchangeId}/postings` [HTTP /internal]: synchronous read from ledger-service (ADR-0017) |
| 14 | `GET /ops/v1/exchanges/{exchangeId}/compliance-record` [HTTP] |
| 16 | `GET /internal/v1/compliance-records/{exchangeId}` [HTTP /internal]: synchronous read from compliance-service (ADR-0017) |
| 18 | `GET /ops/v1/operator-actions`, `subjectType` `EXCHANGE`, `subject` the Exchange ID [HTTP] |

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
