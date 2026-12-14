# UC-15 Return an unassigned deposit

| | |
|---|---|
| Goal | Keep and record coins sent to a Deposit Address that no Exchange holds, and return them to their sender when an operator gives an address. |
| Primary actor | Operator |
| Trigger | custody-service reports a deposit with no Exchange ID: the address is in the pool, free, or released after its cooldown. |
| Preconditions | The deposit reached the confirmations its Asset needs and its Posting is recorded, or its last return failed. |
| Specs | [unassigned-deposits](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/unassigned-deposits/spec.md), [deposit-notification](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-notification/spec.md), [custody-transfers](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/custody-transfers/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md), [write-offs](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/write-offs/spec.md) |
| ADRs | [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0031](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0031-losses-are-written-off-after-an-operator-approves.md) |

## 15.1 Record and return an unassigned deposit

![UC-15: an unassigned deposit is recorded, posted and returned on an operator's order, as 21 numbered steps](img/uc15_return_an_unassigned_deposit.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| `ACCOUNT_A to ACCOUNT_B` in a Posting (step table) | Debit the first account, credit the second |
| Compliance API | The Internal Compliance API, shortened to fit its lane |
| `key` (step table) | 40 hex characters from the transfer ID and the Deposit Address; it stands in for an Exchange ID in references |

| Step | Detail |
|---|---|
| 1 | `DepositNotification` with no Exchange ID [Kafka `custody.deposit-notifications.v1`] |
| 2 | One record per transfer ID and Deposit Address |
| 3 | `PostingRequestedEvent` `CUSTODY` to `OWED_TO_UNKNOWN_SENDERS`, ref `key:DEPOSIT_POSTING_TRIGGERED` [Kafka `ledger-posting-requests`] |
| 4, 18 | `PostingProcessedEvent` [Kafka `ledger-posting-results`] |
| 6 | `GET /ops/v1/unassigned-deposits` [HTTP] |
| 7 | `POST /ops/v1/unassigned-deposits/{id}/return`, address, reason, Idempotency-Key [HTTP] |
| 8 | [HTTP /internal]: private-network call (ADR-0017) |
| 9 | `GET /internal/v1/network-fees/{asset}` [HTTP /internal] |
| 10 | Screen the destination, ref `depositId:RETURN_DESTINATION:U` [HTTP /internal] |
| 11–13 | One transaction: `RETURN_TRIGGERED`, the `RETURN_UNASSIGNED_DEPOSIT` operator action and the outbox row for 13 |
| 13 | `RequestTransferCommand` `RETURN_DEPOSIT` [Kafka `custody.transfer-requests.v1`] |
| 14 | Send from the deposit wallet [HTTPS], once under a claim (ADR-0022) |
| 15 | `TransferSettledEvent` with no Exchange ID [Kafka `custody.transfer-results.v1`] |
| 17 | `PostingRequestedEvent` `OWED_TO_UNKNOWN_SENDERS` to `CUSTODY`, ref `key:RETURN_POSTING_TRIGGERED:1` [Kafka `ledger-posting-requests`] |
| 20 | `RETURN_DESTINATION_REFUSED` operator action |
| 21 | 400, nothing sent |

Every Kafka event is written through the sender's outbox, keyed by the Deposit Address since there is no Exchange.

**Narrative.** No Workflow runs for an unassigned deposit. exchange-service's consumers and the Unassigned Deposits domain carry it. A confirmed deposit is posted as owed to its unknown sender. An operator lists unassigned deposits and orders a return to an address they give. The address is validated, screened by compliance-service, and for BTC and ETH the fee estimate is read. Then one transaction moves the deposit to `RETURN_TRIGGERED`, publishes the transfer request and records the operator action. custody-service sends once under a claim, and the result settles the return and its Posting.

## Alternate and error flows

- **Return failed.** `RETURN_FAILED`, with any network fee posted under `key:RETURN_FEE_POSTING_TRIGGERED:attempt`. The deposit is returnable again.
- **Deposit no larger than the fee (BTC, ETH).** The return is refused.
- **Refused Posting.** `POST /ops/v1/unassigned-deposits/{id}/posting-retry` (`RETRY_UNASSIGNED_POSTING`) requests it again under the next numbered reference, rebuilt from the deposit.
- **Same Idempotency-Key, other destination or reason.** 422 `CSW-EXC-0018`. Two returns at once send one request.
- **Drop before confirmation.** `DROPPED`, never posted or returned.
- **Drop after the Posting, before a return.** A mirror Posting `key:DEPOSIT_DROPPED` reverses it.
- **Drop after the return went out.** A pending write-off is recorded against `CUSTODY` (UC-19).
- **Dead letters.** A transfer result that cannot be applied goes to `custody.transfer-results.v1-dlq` and is logged at ERROR.

## Postconditions

- The deposit is returned and posted (`RETURN_POSTING_COMPLETED`), dropped, or waits in a state an operator can act on.
- `OWED_TO_UNKNOWN_SENDERS` holds what such deposits still wait to be returned.
- Every return order is in the operator audit trail under `UNASSIGNED_DEPOSIT`.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/unassigneddeposit/UnassignedDepositNotifiedHandler.java`, `UnassignedDepositPostedHandler.java`, `UnassignedDepositReturnService.java`, `UnassignedDepositReturnSettledHandler.java`, `UnassignedDepositDroppedHandler.java`
- `.../application/controller/ops/UnassignedDepositController.java`
- `.../application/stream/DepositNotificationConsumer.java`, `TransferResultConsumer.java`, `PostingResultConsumer.java`
- `.../infrastructure/client/compliance/ComplianceServiceScreeningAdapter.java` (`screenForUnassignedDeposit`)
- Business test: `UnassignedDepositBusinessTest` (`shouldRecordReturnAndRecordTheReturnOfADepositNoExchangeHeld`, `shouldRefuseAReturnToADestinationScreeningRefusesAndSendNothing`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
