# UC-14 Refund a cooldown deposit

| | |
|---|---|
| Goal | Refund a Cooldown deposit (coins in the Exchange's own Asset sent after it is done) to the Refund Address on file, once the deposit and the address are screened, and keep the Deposit Address until it settles. |
| Primary actor | Extra Deposit Workflow (system). The Guest gives a Refund Address; the Operator decides a held deposit or a held address. |
| Trigger | A deposit notification in the Exchange's own Asset once its own Status is Finished or Refunded, or Expired with its cooldown started. |
| Preconditions | The Deposit Address has not been released yet. The amount is not below the Asset's minimum returnable amount. |
| Specs | [extra-deposits](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/extra-deposits/spec.md), [refund-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/refund-screening/spec.md), [cooldown-deposit-review](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/cooldown-deposit-review/spec.md), [cooldown-deposit-refund-pending](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/cooldown-deposit-refund-pending/spec.md), [unclaimed-funds](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/unclaimed-funds/spec.md), [compliance-review](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/compliance-review/spec.md), [deposit-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-screening/spec.md) |
| ADRs | [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0026](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0026-an-operator-action-is-recorded-in-the-transaction-of-its-change.md), [ADR-0029](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0029-the-deposit-address-release-asks-for-no-result.md) |

Three diagrams: the screened refund to an address on file, the review of a held deposit, and the wait in Refund Pending with the holding move and a later claim.

## 14.1 Screen and refund to the Refund Address on file

![UC-14.1: a cooldown deposit and the Refund Address are screened and the deposit refunded, as 25 numbered steps](img/uc14_refund_a_cooldown_deposit_1.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Shortened lane names | Extra Deposit: Extra Deposit Workflow. Custody API: Internal Custody API. Address Pool: Deposit Address Pool |
| `Xhash` | `X` plus the first 10 hex of the SHA-256 of the transfer ID; results with it go to this Workflow, not the Exchange's |
| `ACCOUNT_A to ACCOUNT_B` in a Posting | Debit the first account, credit the second |
| `screeningResult` | One signal for both the deposit screening and the Refund Address screening |

| Step | Detail |
|---|---|
| 1 | Kafka `custody.deposit-notifications.v1`: own Asset, Exchange done |
| 2 | Kind `COOLDOWN`; the Exchange's Status is unchanged |
| 3 | Temporal signal-with-start, through the outbox |
| 4 | Temporal Activity, reference `exchangeId:Xhash:DEPOSIT:1` |
| 5 | Kafka `ledger-posting-requests`: `CUSTODY to OWED_TO_GUESTS` |
| 6 | Kafka `ledger-posting-results` |
| 7 | Temporal signal |
| 8 | Temporal Activity |
| 9 | Kafka `compliance-deposit-screening-requests`, reference `exchangeId:Xhash:SCREENING:1` |
| 10 | Kafka `compliance-deposit-screening-results` |
| 11 | Temporal signal |
| 12 | Temporal Activity |
| 13 | Kafka `compliance-address-screening-requests`, reference `exchangeId:Xhash:ADDRESS:1` |
| 14 | Kafka `compliance-address-screening-results` |
| 15 | Temporal signal |
| 16 | Temporal Activity |
| 17 | `GET /internal/v1/network-fees/{asset}` (HTTP /internal). BTC and ETH pay their fee in themselves, so the refund sends the amount less the fee estimate |
| 18 | Kafka `custody.transfer-requests.v1`, reference `exchangeId:Xhash:RETURN:1` |
| 19 | Kafka `custody.transfer-results.v1` |
| 20 | Temporal signal |
| 21 | Temporal Activity, reference `exchangeId:Xhash:RETURNED:1` |
| 22 | Kafka `ledger-posting-requests` |
| 23 | Kafka `ledger-posting-results` |
| 24 | Temporal signal; the record is settled and the cooldown restarts |
| 25 | Through an Activity and the outbox to Kafka `custody.deposit-address-releases.v1`, once |

**Narrative.** A Cooldown deposit is posted and screened like a deposit, with its own Workflow. The Exchange's Status stays Finished, Refunded or Expired. A proceed leads to a fresh screening of the Refund Address on file. A second proceed orders the refund in the same Activity, less the fee for BTC and ETH, whole for USDT and USDC. Once the refund's Posting is recorded, the record is settled and the cooldown's close time moves to now plus `EXCHANGE_DEPOSIT_ADDRESS_COOLDOWN`. The record's Workflow then releases the address, unless the time has moved again or another record still keeps it.

## 14.2 Review of a held cooldown deposit

![UC-14.2: an operator reviews a held cooldown deposit, as 10 numbered steps](img/uc14_refund_a_cooldown_deposit_2.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Compliance API | The Internal Compliance API: compliance-service's private-network routes (ADR-0017) |
| Re-screen | Also offered on its own: `POST .../cooldown-deposits/{transferId}/re-screen` (`RESCREEN_COOLDOWN_DEPOSIT`) |

| Step | Detail |
|---|---|
| 1 | `POST /ops/v1/exchanges/{id}/cooldown-deposits/{transferId}/review-decision`, `REFUND` or `KEEP` (HTTP) |
| 2 | `GET /internal/v1/compliance-records/{exchangeId}`, the latest screening result (HTTP /internal) |
| 3 | `POST /internal/v1/compliance-records/{exchangeId}/review-decisions` (HTTP /internal) |
| 4 | Records the outcome, the deposit reference, the operator and the key |
| 5 | The record change and the `REFUND_COOLDOWN_DEPOSIT` or `KEEP_COOLDOWN_DEPOSIT` action in one transaction |
| 6 | Temporal signal, through the outbox |
| 7 | Temporal Activity |
| 8 | Kafka `compliance-deposit-screening-requests`, reference `exchangeId:Xhash:SCREENING:n` |
| 9 | Temporal Activity: screens the Refund Address, then refunds as in 14.1 |
| 10 | `POST .../cooldown-deposits/{transferId}/report` with the time the report was made (HTTP) |

**Narrative.** A held deposit puts the Exchange under review, shown as Verifying. The operator decides on the Ops Console. The decision is recorded in compliance-service first, then the record changes with its operator action in one transaction (ADR-0026). When the screening vendor could not answer, a `REFUND` screens the deposit again instead of refunding. A `KEEP` blocks the deposit until a later `REFUND` or a drop, and a report is due until the operator records when it was made.

## 14.3 No Refund Address: wait, holding move and claim

![UC-14.3: with no Refund Address the deposit waits, moves to the holding wallet and is claimed, as 20 numbered steps](img/uc14_refund_a_cooldown_deposit_3.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| `alt` frame | Address before the holding move, or the move and a later claim |
| `ADDRESS_HELD` | After any move, a Guest's address waits for an operator's release |

| Step | Detail |
|---|---|
| 1 | Temporal Activity |
| 2 | Stage `REFUND_ADDRESS_MISSING`; the Exchange reads Refund Pending |
| 3 | `POST /v1/guest/exchanges/{id}/refund-address` (HTTP) |
| 4 | Temporal signal for each waiting record, through the outbox |
| 5 | Temporal Activity: screen and refund from the Deposit Address as in 14.1 |
| 6 | Temporal Activity |
| 7 | Kafka `custody.transfer-requests.v1`, reference `exchangeId:Xhash:HOLD:1` |
| 8 | Kafka `custody.transfer-results.v1` |
| 9 | Temporal signal |
| 10 | Temporal Activity; requests reference `exchangeId:Xhash:HELD:1` |
| 11 | Kafka `ledger-posting-requests`: `HOLDING_WALLET to CUSTODY` |
| 12 | Kafka `ledger-posting-results` |
| 13 | Temporal signal; the cooldown restarts and the address is released at its close |
| 14 | `POST` refund-address (HTTP) |
| 16 | `POST /ops/v1/exchanges/{id}/held-refund-address`, `RELEASE` (HTTP) |
| 17 | Temporal signal, through the outbox |
| 18 | Temporal Activity, reference `exchangeId:Xhash:CLAIM:1` |
| 19 | `RequestTransferCommand` `REFUND_FROM_HOLDING`, Kafka `custody.transfer-requests.v1` |
| 20 | Kafka `custody.transfer-results.v1` |

**Narrative.** With no Refund Address on file the record waits, and the Exchange reads Refund Pending on top of its own Status. One Refund Address, from the Guest or an operator, serves every waiting record. After the holding-move delay, 7 days by default, a deposit worth more than twice the fee moves to the holding wallet. Its Posting settles the move, restarts the cooldown and lets the address go at its close. A Guest's address given after the move is held until an operator releases it. Then the address is screened and the refund is sent from the holding wallet.

## Alternate and error flows

- **Screening holds or refuses the deposit.** 14.2.
- **Screening has no decision in time.** Past `EXCHANGE_SCREENING_TIMEOUT` the Workflow logs at ERROR, marks the record delayed and keeps waiting. A retry screens under `SCREENING:{n+1}`.
- **Refund Address not cleared.** `REFUND_SCREENING_FAILED`. Coins stay where they are. An operator retries or gives another address, screened under `ADDRESS:{n+1}`.
- **Fee estimate unreadable, or at least the amount.** `REFUND_UNAVAILABLE` for an operator.
- **Amount no larger than twice the fee at the timer.** Nothing moves, and nothing is refunded.
- **Move fee read or move failed.** `HOLDING_MOVE_FAILED` at ERROR. That record is not told of an address. An operator's retry or address leads to a refund from the Deposit Address.
- **Return or close ordered while coins are moving or held.** 409 `CSW-EXC-0040`.
- **Drop.** A drop before the move reverses the deposit Posting. A drop after a move was requested is recorded on the record (`droppedAt`) with no Posting.

## Postconditions

- The record is settled: refunded and posted, closed, kept with its report recorded, or nothing to refund.
- The Exchange shows its own Status again.
- The cooldown restarted at the settlement and the Deposit Address is released once at its close.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExtraDepositWorkflowImpl.java` (`run`, `waitForAChange`, `releaseAfterTheCooldown`)
- `.../infrastructure/workflow/ExtraDepositActivitiesImpl.java`
- `.../domain/exchange/ExtraDepositStepper.java`, `CooldownDepositReviewService.java`, `ComplianceRecordProvider.java`, `ComplianceReviewRecorder.java`, `HeldRefundAddressService.java`, `RefundAddressService.java`
- `.../application/controller/ops/CooldownDepositController.java`
- `.../application/stream/DepositScreeningResultConsumer.java`, `AddressScreeningResultConsumer.java`
- `compliance-service/compliance-service/src/main/java/com/cryptoswap/compliance/application/controller/record/InternalComplianceRecordController.java`
- Business tests: `CooldownDepositReviewBusinessTest`, `CooldownDepositRefundPendingBusinessTest`, `ExtraDepositBusinessTest` (`shouldScreenRefundLessTheFeeAndReleaseAfterTheRestartedCooldownADepositToAnExpiredExchange`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
