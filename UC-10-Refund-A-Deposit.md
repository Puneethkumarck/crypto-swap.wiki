# UC-10 Refund a deposit

| | |
|---|---|
| Goal | Send the Guest's deposit back to their Refund Address when the Exchange cannot complete, with no Margin taken and only after that address is screened again. |
| Primary actor | Guest (gives the Refund Address); the Exchange Workflow drives the rest. An Operator orders a return from the Venue. |
| Trigger | A refund is due: the amount received is outside the pair's limits, the Guest declined a new Estimate or did not answer it in 24 hours, a review refused the deposit (UC-17), or an operator ordered a refund or a return (UC-18). |
| Preconditions | The deposit is confirmed and posted to the Ledger (UC-04, UC-21). For a refund from custody, the coins are still at the Deposit Address. For a return from the Venue, the deposit was swept (UC-07). |
| Specs | [exchange-refund](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-refund/spec.md), [refund-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/refund-screening/spec.md), [unclaimed-funds](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/unclaimed-funds/spec.md), [exchange-operator-recovery](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-operator-recovery/spec.md), [custody-transfers](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/custody-transfers/spec.md), [venue-withdrawals](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-withdrawals/spec.md), [compliance-screening](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/compliance-screening/spec.md) |
| ADRs | [ADR-0009](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0009-exchange-id-to-view-action-secret-to-act.md), [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0031](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0031-losses-are-written-off-after-an-operator-approves.md) |

Four diagrams, one per route:

1. Refund from custody, with the Refund Address screened again.
2. The holding move of a deposit nobody claims, and a later claim.
3. Sell-back of a converted or part-converted deposit before its return from the Venue.
4. The screened return from the Venue.

## 10.1 Refund from custody

![UC-10.1: the Refund Address is screened again and the deposit is refunded from custody, as 23 numbered steps](img/uc10_refund_a_deposit_1.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Custody API, Compliance API | The Internal Custody API and the Internal Compliance API, on the private network (ADR-0017) |
| Kafka topic in a step | Written through the sender's outbox (ADR-0014). Replies from custody, compliance and ledger go out through their own outboxes |

| Step | Detail |
|---|---|
| 1 | Temporal Activity, with the reason |
| 2 | Stage `REFUND_ADDRESS_MISSING`, Status Refund Pending |
| 3 | The Guest gives the Refund Address with the action secret or an emailed token |
| 4 | `POST /v1/guest/exchanges/{id}/refund-address` with an `Idempotency-Key` (HTTP) |
| 5 | Private-network route (HTTP /internal) |
| 6 | Private-network route, reference `exchangeId:REFUND_ADDRESS:G` |
| 8 | Temporal signal `refundAddressGiven`, sent through the outbox |
| 9 | Kafka `compliance-address-screening-requests`, reference `exchangeId:REFUND_SCREENING_TRIGGERED:n` |
| 10 | Kafka `compliance-address-screening-results` |
| 11 | Temporal signal |
| 12 | Temporal Activity |
| 13 | `GET /internal/v1/network-fees/{asset}` (HTTP /internal) |
| 14 | Kafka `custody.transfer-requests.v1`, reference `exchangeId:REFUND_TRIGGERED` |
| 15 | Send from the deposit wallet with a `sequenceId` (HTTPS) |
| 16 | Kafka `custody.transfer-results.v1` |
| 17 | Temporal signal |
| 18 | Temporal Activity: Stage `REFUND_COMPLETED`, Status Refunded |
| 19 | Kafka `ledger-posting-requests`, reference `exchangeId:REFUND_POSTING_TRIGGERED` |
| 20 | Kafka `ledger-posting-results` |
| 21 | Temporal signal carrying the Posting result |
| 22 | Temporal Activity: Stage `REFUND_POSTING_COMPLETED`, then the cooldown starts (UC-11) |
| 23 | Temporal Activity: Stage `REFUND_SCREENING_FAILED`, logged at ERROR |

**Narrative.** The Workflow asks an Activity for the refund. With no Refund Address on file, the Exchange waits in Refund Pending. The Guest gives an address on the status page, with the action secret or an emailed token. The Guest API validates the address with custody-service and screens it with compliance-service before it records anything. It then signals the Workflow through the outbox. Before any send, the Activity screens the address on file again under a numbered reference. A proceed runs the refund in the same Activity. For BTC and ETH it first reads the network-fee estimate and sends the deposit less the fee. USDT and USDC are sent whole. custody-service sends under a claim (ADR-0022) and reports the result. The refund is then posted with no `MARGIN` entry, and the Deposit Address cooldown starts.

## 10.2 Holding move of an unclaimed deposit, and a later claim

![UC-10.2: an unclaimed deposit moves to the holding wallet and a later claim is refunded from it, as 19 numbered steps](img/uc10_refund_a_deposit_2.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it. The first is a durable Workflow timer (ADR-0024) |
| `alt` frame | The Activity decides from the Exchange record when the timer fires |
| Custody API | The Internal Custody API, on the private network (ADR-0017) |
| Kafka topic in a step | Written through the sender's outbox (ADR-0014). Replies from custody, compliance and ledger go out through their own outboxes |

| Step | Detail |
|---|---|
| 1 | Temporal Activity |
| 2 | `GET /internal/v1/network-fees/{asset}` (HTTP /internal) |
| 3 | Kafka `custody.transfer-requests.v1`, reference `exchangeId:HOLDING_MOVE_TRIGGERED` |
| 4 | Kafka `custody.transfer-results.v1` |
| 5 | Temporal signal |
| 6 | Temporal Activity: Stage `HOLDING_MOVE_COMPLETED` |
| 7 | Kafka `ledger-posting-requests`, reference `exchangeId:HOLDING_POSTING_TRIGGERED` |
| 8 | Kafka `ledger-posting-results` |
| 9 | Temporal signal |
| 10 | Temporal Activity: Stage `HOLDING_POSTING_COMPLETED`, then the cooldown starts (UC-11) |
| 11 | Stage `REFUND_UNAVAILABLE`, Status Failed, nothing to refund |
| 12 | `POST` refund-address with the action secret (HTTP) |
| 13 | Refund state `ADDRESS_HELD`, held for an operator |
| 14 | `POST /ops/v1/exchanges/{id}/held-refund-address`, `RELEASE` (HTTP) |
| 15 | Temporal signal `refundAddressGiven`, sent through the outbox |
| 16 | Temporal Activity. Address screening as in 10.1, steps 9 to 11, under the next `REFUND_SCREENING_TRIGGERED` number; then `REFUND_FROM_HOLDING`, reference `exchangeId:HOLDING_REFUND_TRIGGERED` |
| 17 | Kafka `custody.transfer-requests.v1` |
| 18 | Kafka `custody.transfer-results.v1` |
| 19 | Temporal signal, then the refund Posting as in 10.1 |

**Narrative.** A deposit with no Refund Address waits up to the holding-move delay, 7 days by default. When the timer fires, the Activity reads the fee estimate for BTC and ETH. A deposit worth more than twice the fee moves to the single holding wallet, less the fee, and is posted as still owed to the Guest. That lets the Deposit Address go after its cooldown. The claim never expires. A Guest's address given after the move is held for an operator, who releases or refuses it. Once released, the address is screened again and the refund is sent from the holding wallet, posted against `HOLDING_WALLET`. A Guest's address given before the timer fires goes straight to 10.1.

## 10.3 Sell-back of a converted deposit

![UC-10.3: an operator's RETURN sells a converted deposit back, as 16 numbered steps](img/uc10_refund_a_deposit_3.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Sell-back | A Venue Order in the reverse direction, numbered after the forward Venue Orders |
| Shortfall | What the sell-back's yield leaves short of the swept amount, written off to `LOSSES` only after approval (ADR-0031) |

| Step | Detail |
|---|---|
| 1 | `POST /ops/v1/exchanges/{id}/recovery`, action `RETURN`, reason (HTTP) |
| 2 | The order, the `RETURN_FROM_VENUE` operator action and the signal entry in one transaction |
| 3 | Temporal signal |
| 4 | Temporal Activity |
| 5 | Kafka `venue-place-order-commands`: receive Asset back to send Asset, reference `exchangeId:VENUE_ORDER_TRIGGERED:n` |
| 6 | HTTPS |
| 7 | Kafka `venue-venue-order-status-notifications` |
| 8 | Temporal signal |
| 9 | Temporal Activity |
| 10 | Kafka `ledger-posting-requests`, reference `exchangeId:VENUE_ORDER_POSTING_TRIGGERED:n` |
| 11 | Kafka `ledger-posting-results` |
| 12 | Temporal signal |
| 13 | Temporal Activity |
| 14 | Origin `exchangeId:VENUE_RETURN_SHORTFALL`, through the outbox |
| 15 | Temporal signal, posted or rejected, through the outbox |
| 16 | Kafka `ledger-posting-requests`, reference `exchangeId:VENUE_RETURN_SURPLUS_POSTING_TRIGGERED` |

**Narrative.** After a payout that cannot land, or a part conversion, an operator orders a `RETURN`. The order, its operator action and the Workflow signal commit together (ADR-0026). The Workflow sells the bought Asset back for the Asset sent and posts each sell-back. A shortfall becomes a pending write-off. Its approval or rejection signals the Workflow. A surplus is posted. The Guest then gets the whole swept amount back. A part filled, rejected or timed-out sell-back stops in `VENUE_SELL_BACK_FAILED` for an operator's retry.

## 10.4 Screened return from the Venue

![UC-10.4: the screened return of the swept amount from the Venue, as 15 numbered steps](img/uc10_refund_a_deposit_4.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| `payoutSettled` | The return's withdrawal result reaches the Workflow on the payout's signal |
| `withdrawOrderId` | venue-service's last guard against a second withdrawal (ADR-0022) |

| Step | Detail |
|---|---|
| 1 | Temporal Activity |
| 2 | Kafka `compliance-address-screening-requests`, reference `exchangeId:REFUND_SCREENING_TRIGGERED:n` |
| 3 | Kafka `compliance-address-screening-results` |
| 4 | Temporal signal |
| 5 | Temporal Activity: Stage `VENUE_RETURN_TRIGGERED`, Status Failed |
| 6 | Kafka `venue-withdraw-commands`, swept amount, reference `exchangeId:VENUE_RETURN_TRIGGERED` |
| 7 | Withdrawal to the Refund Address with `withdrawOrderId` (HTTPS) |
| 8 | Kafka `venue-withdrawal-status-notifications` |
| 9 | Temporal signal |
| 10 | Temporal Activity: Stage `VENUE_RETURN_COMPLETED`, Status Refunded |
| 11 | Kafka `ledger-posting-requests`, reference `exchangeId:VENUE_RETURN_POSTING_TRIGGERED` |
| 12 | Kafka `ledger-posting-results` |
| 13 | Temporal signal |
| 14 | Temporal Activity: Stage `REFUND_SCREENING_FAILED`; the coins stay at the Venue |
| 15 | Stage `VENUE_RETURN_ADDRESS_MISSING`, Status Refund Pending |

**Narrative.** The return withdraws from the Venue, so the Venue takes its fee from the amount and no fee estimate is read. The Refund Address is screened first. A proceed publishes the withdrawal in the same Activity. The completed return is posted like a payout: `OWED_TO_GUESTS` against `VENUE`, the fee to `NETWORK_FEES`, rounding left at the Venue to `MARGIN`.

## Alternate and error flows

- **No Refund Address (10.1).** The Workflow waits for the Guest's address until the holding-move timer fires (10.2). An operator can set one with `POST /ops/v1/exchanges/{exchangeId}/refund-address` (action `SET_REFUND_ADDRESS`).
- **Refused at acceptance.** An address that screening does not clear is answered 400 `CSW-EXC-0048`, and nothing is recorded.
- **Deposit no larger than the fee (BTC, ETH).** The Exchange moves to `REFUND_UNAVAILABLE`, reads Failed with `NOTHING_TO_REFUND`, and the Workflow completes. The deposit stays owed to the Guest in the Ledger.
- **Fee estimate unreadable.** Retried at most 10 times, then `REFUND_FAILED` for an operator.
- **Refund failed or timed out.** After `EXCHANGE_REFUND_TIMEOUT` (2 hours) or a failed result, `REFUND_FAILED`. The operator's retry after a failure screens again and sends under `:2`. A retry after a timeout repeats the same reference unscreened (UC-18).
- **Refund Posting refused or late.** `REFUND_POSTING_FAILED`. The Guest has the coins, so the Exchange stays Refunded and the cooldown still starts.
- **Screening stopped.** `REFUND_SCREENING_FAILED` reads Refund Pending with `delayed` true. An operator retries or gives another address, each screened under the next number.
- **Move failed.** `HOLDING_MOVE_FAILED` waits for an operator. An operator's address there is refunded from the Deposit Address.
- **Sell-back or shortfall stopped.** `VENUE_SELL_BACK_FAILED`, `VENUE_SELL_BACK_POSTING_FAILED` or `VENUE_RETURN_SHORTFALL_FAILED` wait for an operator's `RETRY`.
- **Return failed.** `VENUE_RETURN_FAILED`. A balance refusal at Binance waits for the Venue to be funded.

## Postconditions

- The Exchange is Refunded (`REFUND_POSTING_COMPLETED`, `VENUE_RETURN_COMPLETED`), or Failed with nothing to refund, or stopped for an operator.
- The Ledger holds the refund with no Margin, or the holding move as still owed to the Guest.
- The Deposit Address cooldown has started (UC-11).

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`refund`, `screenAndSend`, `holdUnclaimed`, `awaitClaim`, `returnConvertedDeposit`, `screenAndSendVenueReturn`)
- `.../infrastructure/workflow/RefundActivitiesImpl.java`, `RefundScreeningActivitiesImpl.java`, `RefundPostingActivitiesImpl.java`, `HoldingActivitiesImpl.java`, `HoldingPostingActivitiesImpl.java`, `ReturnActivitiesImpl.java`
- `.../domain/exchange/RefundAddressService.java`, `OperatorRefundAddressService.java`, `HeldRefundAddressService.java`, `RefundRequester.java`, `HoldingMoveRequester.java`
- `.../infrastructure/client/compliance/ComplianceServiceScreeningAdapter.java` (screening at acceptance through `POST /internal/v1/screenings/recipient-address`)
- `.../application/stream/AddressScreeningResultConsumer.java`, `TransferResultConsumer.java`, `PostingResultConsumer.java`, `WithdrawalResultConsumer.java`, `VenueOrderResultConsumer.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/transfer/model/core/TransferPurpose.java`
- Business tests: `ExchangeRefundBusinessTest`, `RefundScreeningBusinessTest`, `HoldingWalletBusinessTest`, `RecoveryBusinessTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
