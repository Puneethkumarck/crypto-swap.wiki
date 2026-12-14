# UC-19 Approve a write-off

| | |
|---|---|
| Goal | Record a loss in the Ledger's `LOSSES` account only after a person has looked at it, so `CUSTODY` and `OWED_TO_UNKNOWN_SENDERS` keep matching what custody holds. |
| Primary actor | Operator |
| Trigger | exchange-service finds a loss: an extra or unassigned deposit dropped after its return went out, or the shortfall of a converted deposit's return from the Venue (UC-10). |
| Preconditions | The finder recorded a pending Write-off with a unique origin. Nothing is posted yet. |
| Specs | [write-offs](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/write-offs/spec.md), [ledger-postings](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/ledger-postings/spec.md), [operator-audit-trail](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/operator-audit-trail/spec.md), [exchange-operator-recovery](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-operator-recovery/spec.md), [deposit-drop](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-drop/spec.md) |
| ADRs | [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0031](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0031-losses-are-written-off-after-an-operator-approves.md) |

## 19.1 Record, approve and post a Write-off

![UC-19: a Write-off is recorded, then approved and posted or rejected, as 21 numbered steps](img/uc19_approve_a_write_off.svg)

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
| 1 | The Result Consumer that applies the drop or the transfer result finds the loss. It writes `WriteOffDueEntry` with origin, amount and credited account, in the transaction that finds the loss |
| 3 | Logged at ERROR with ID, subject, Asset, amount and origin; a state change inside the Write-offs domain |
| 4 | `GET /ops/v1/write-offs` [HTTP] |
| 6 | `POST /ops/v1/write-offs/{writeOffId}/approval`, reason, Idempotency-Key [HTTP] |
| 7–9 | One transaction: the Write-off's move to `POSTING_TRIGGERED`, the `APPROVE_WRITE_OFF` operator action and the outbox row for 9 |
| 9 | `PostingRequestedEvent`: debit `LOSSES`, credit `CUSTODY` or `OWED_TO_UNKNOWN_SENDERS`, ref `writeOffId:WRITE_OFF_POSTING_TRIGGERED` [Kafka `ledger-posting-requests`] |
| 11 | `PostingProcessedEvent` [Kafka `ledger-posting-results`] |
| 12 | A result for a Write-off reference goes to the Write-off, never to an Exchange |
| 13, 15 | State changes inside the Write-offs domain |
| 14, 21 | Origin `exchangeId:VENUE_RETURN_SHORTFALL`: `shortfallSettled` through the outbox [Temporal signal] |
| 16 | `POST /ops/v1/write-offs/{writeOffId}/posting-retry` [HTTP] |
| 17 | Same entries, ref `writeOffId:WRITE_OFF_POSTING_TRIGGERED:2` [Kafka `ledger-posting-requests`] |
| 18 | `POST /ops/v1/write-offs/{writeOffId}/rejection`, reason [HTTP] |
| 19–20 | One transaction; nothing is published |

Kafka events here are written through exchange-service's outbox, keyed by the Exchange ID or, with none, the Deposit Address.

**Narrative.** The code that finds a loss schedules a Write-off through the outbox with an origin unique to that loss, so finding it again records nothing new. The Write-off waits as pending and is logged at ERROR. An operator lists Write-offs and approves or rejects each one with a reason. An approval moves it to `POSTING_TRIGGERED`, publishes its Posting under a fixed reference and records the operator action, all in one transaction. ledger-service records the Posting once per reference. A rejection posts nothing and is final. When the Write-off is a return's shortfall, its outcome signals the Exchange's Workflow, which goes on to the withdrawal or stops for a retry.

## Alternate and error flows

- **Order on a Write-off that is not `PENDING`.** Refused with 409, and nothing is published. A rejected Write-off can never be approved, retried or posted.
- **Two orders at once.** One changes the Write-off. The other answers 409.
- **Same key, other action or reason.** 422 `CSW-EXC-0018`. Same key and body: 200 with the Write-off as it stands.
- **Refused Posting.** `POSTING_FAILED`. Retries go out under `:2`, `:3` and so on, with the same entries. A refused shortfall Posting does not stop the Exchange.
- **Wrong Write-off already posted.** Not reversed in v1. A correction is a new Posting.

## Postconditions

- An approved Write-off is posted once to `LOSSES`, against the account the coins left.
- A rejected Write-off posts nothing.
- Every decision is in the operator audit trail under subject type `WRITE_OFF`.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/writeoff/WriteOffCommandHandler.java`, `WriteOffPostedHandler.java`, `WriteOffQueryHandler.java`
- `.../infrastructure/stream/WriteOffDueEntry.java`, `ExchangeOutboxHandler.java`
- `.../application/controller/ops/WriteOffController.java`
- `.../application/stream/PostingResultConsumer.java` (`WriteOff.isPostingReference`)
- `.../infrastructure/workflow/ShortfallSignalEntry.java`
- Business tests: `ExtraDepositBusinessTest` (`shouldWriteOffAReturnedDepositThatIsThenDroppedOnceAnOperatorApprovesIt`), `RecoveryBusinessTest` (`shouldSellBackAConvertedDepositWriteOffItsShortfallAndReturnTheSweptAmount`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
