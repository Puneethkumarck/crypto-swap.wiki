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

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant WEB as Status Page
  participant GAPI as Guest API
  participant CAPI as Internal Custody API
  participant CMP as Internal Compliance API
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant SCR as Screening Consumers
  participant TX as Transfer Executor
  participant BG as BitGo
  participant RC as Result Consumers
  participant LED as Posting Consumer

  WF->>ACT: request refund, reason [Temporal Activity]
  alt no Refund Address on file
    ACT-->>WF: Stage REFUND_ADDRESS_MISSING, Status Refund Pending
    G->>WEB: Refund Address, action secret or token
    WEB->>GAPI: POST /v1/guest/exchanges/id/refund-address, Idempotency-Key [HTTP]
    GAPI->>CAPI: validate address for the Asset sent [HTTP /internal]
    GAPI->>CMP: screen address, ref exchangeId:REFUND_ADDRESS:G [HTTP /internal]
    CMP-->>GAPI: proceed
    GAPI->>WF: refundAddressGiven, through the outbox [Temporal signal]
  end
  ACT->>SCR: AddressScreeningRequest, ref exchangeId:REFUND_SCREENING_TRIGGERED:n [Kafka compliance-address-screening-requests]
  SCR->>RC: AddressScreeningDecision [Kafka compliance-address-screening-results]
  RC->>WF: addressScreened [Temporal signal]
  alt proceed
    WF->>ACT: apply proceed [Temporal Activity]
    opt BTC or ETH
      ACT->>CAPI: GET /internal/v1/network-fees/asset [HTTP /internal]
    end
    ACT->>TX: RequestTransferCommand REFUND, ref exchangeId:REFUND_TRIGGERED [Kafka custody.transfer-requests.v1]
    TX->>BG: send from the deposit wallet, sequenceId [HTTPS]
    TX->>RC: TransferSettledEvent [Kafka custody.transfer-results.v1]
    RC->>WF: transferSettled [Temporal signal]
    WF->>ACT: REFUND_COMPLETED, Status Refunded [Temporal Activity]
    ACT->>LED: PostingRequestedEvent, ref exchangeId:REFUND_POSTING_TRIGGERED [Kafka ledger-posting-requests]
    LED->>RC: PostingProcessedEvent POSTED [Kafka ledger-posting-results]
    RC->>WF: depositPosted, the Posting result [Temporal signal]
    WF->>ACT: REFUND_POSTING_COMPLETED, start the cooldown (UC-11) [Temporal Activity]
  else hold, refuse or no decision in time
    WF->>ACT: REFUND_SCREENING_FAILED, log at ERROR [Temporal Activity]
    Note over WF: waits with no timeout for an operator (UC-18)
  end
```

| Element | Meaning |
|---|---|
| `actor` | A persona |
| `participant` | A component from the [component map](Context-Component-Map) |
| `[HTTP]`, `[HTTP /internal]`, `[HTTPS]` | Synchronous call: public route, private-network route (ADR-0017), vendor API |
| `[Kafka topic]` | Asynchronous event written through the sender's outbox (ADR-0014). Replies from custody, compliance and ledger go out through their own outboxes. |
| `[Temporal signal]`, `[Temporal Activity]` | A signal into the Workflow, or an Activity the Workflow runs |
| Dashed arrow | The Activity's answer back to the Workflow |

**Narrative.** The Workflow asks an Activity for the refund. With no Refund Address on file, the Exchange waits in Refund Pending. The Guest gives an address on the status page, with the action secret or an emailed token. The Guest API validates the address with custody-service and screens it with compliance-service before it records anything. It then signals the Workflow through the outbox. Before any send, the Activity screens the address on file again under a numbered reference. A proceed runs the refund in the same Activity. For BTC and ETH it first reads the network-fee estimate and sends the deposit less the fee. USDT and USDC are sent whole. custody-service sends under a claim (ADR-0022) and reports the result. The refund is then posted with no `MARGIN` entry, and the Deposit Address cooldown starts.

## 10.2 Holding move of an unclaimed deposit, and a later claim

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  actor OP as Operator
  participant GAPI as Guest API
  participant OAPI as Ops Console API
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant CAPI as Internal Custody API
  participant TX as Transfer Executor
  participant RC as Result Consumers
  participant LED as Posting Consumer

  Note over WF: REFUND_ADDRESS_MISSING, timer set to entry time plus EXCHANGE_HOLDING_MOVE_DELAY
  WF->>ACT: holding-move timer fired, decide from the record [Temporal Activity]
  opt BTC or ETH
    ACT->>CAPI: GET /internal/v1/network-fees/asset [HTTP /internal]
  end
  alt deposit larger than twice the fee
    ACT->>TX: RequestTransferCommand MOVE_TO_HOLDING, ref exchangeId:HOLDING_MOVE_TRIGGERED [Kafka custody.transfer-requests.v1]
    TX->>RC: TransferSettledEvent [Kafka custody.transfer-results.v1]
    RC->>WF: transferSettled [Temporal signal]
    WF->>ACT: HOLDING_MOVE_COMPLETED [Temporal Activity]
    ACT->>LED: PostingRequestedEvent, ref exchangeId:HOLDING_POSTING_TRIGGERED [Kafka ledger-posting-requests]
    LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
    RC->>WF: depositPosted [Temporal signal]
    WF->>ACT: HOLDING_POSTING_COMPLETED, start the cooldown (UC-11) [Temporal Activity]
  else too small to move
    ACT-->>WF: REFUND_UNAVAILABLE, Status Failed, nothing to refund
  end
  G->>GAPI: POST refund-address with action secret [HTTP]
  GAPI-->>G: refund state ADDRESS_HELD, held for an operator
  OP->>OAPI: POST /ops/v1/exchanges/id/held-refund-address, RELEASE [HTTP]
  OAPI->>WF: refundAddressGiven, through the outbox [Temporal signal]
  WF->>ACT: screen the address, then REFUND_FROM_HOLDING, ref exchangeId:HOLDING_REFUND_TRIGGERED [Temporal Activity]
  ACT->>TX: RequestTransferCommand REFUND_FROM_HOLDING [Kafka custody.transfer-requests.v1]
  TX->>RC: TransferSettledEvent [Kafka custody.transfer-results.v1]
  RC->>WF: transferSettled, then the refund Posting as in 10.1 [Temporal signal]
```

| Element | Meaning |
|---|---|
| `Note over WF` | A durable Workflow timer (ADR-0024) |
| `alt` / `else` | The Activity decides from the Exchange record when the timer fires |
| Step 16 | Address screening as in 10.1, steps 9 to 11, under the next `REFUND_SCREENING_TRIGGERED` number |

**Narrative.** A deposit with no Refund Address waits up to the holding-move delay, 7 days by default. When the timer fires, the Activity reads the fee estimate for BTC and ETH. A deposit worth more than twice the fee moves to the single holding wallet, less the fee, and is posted as still owed to the Guest. That lets the Deposit Address go after its cooldown. The claim never expires. A Guest's address given after the move is held for an operator, who releases or refuses it. Once released, the address is screened again and the refund is sent from the holding wallet, posted against `HOLDING_WALLET`. A Guest's address given before the timer fires goes straight to 10.1.

## 10.3 Sell-back of a converted deposit

```mermaid
sequenceDiagram
  autonumber
  actor OP as Operator
  participant OAPI as Ops Console API
  participant OBX as Exchange Outbox
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant VOX as Venue Order Executor
  participant BN as Binance
  participant RC as Result Consumers
  participant LED as Posting Consumer
  participant WO as Write-offs

  Note over WF: stopped in PAYOUT_FAILED, or in VENUE_ORDER_FAILED after a part conversion
  OP->>OAPI: POST /ops/v1/exchanges/id/recovery, action RETURN, reason [HTTP]
  OAPI->>OBX: order, RETURN_FROM_VENUE action, signal entry in one transaction
  OBX->>WF: recoveryOrdered [Temporal signal]
  WF->>ACT: request sell-back [Temporal Activity]
  ACT->>VOX: PlaceVenueOrderCommand, receive Asset back to send Asset, ref exchangeId:VENUE_ORDER_TRIGGERED:n [Kafka venue-place-order-commands]
  VOX->>BN: place Venue Order [HTTPS]
  VOX->>RC: VenueOrderSettledEvent [Kafka venue-venue-order-status-notifications]
  RC->>WF: venueOrderSettled [Temporal signal]
  WF->>ACT: apply sell-back, request its Posting [Temporal Activity]
  ACT->>LED: PostingRequestedEvent, ref exchangeId:VENUE_ORDER_POSTING_TRIGGERED:n [Kafka ledger-posting-requests]
  LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
  RC->>WF: depositPosted [Temporal signal]
  WF->>ACT: settle the yield against the swept amount [Temporal Activity]
  alt shortfall
    ACT->>WO: pending write-off, origin exchangeId:VENUE_RETURN_SHORTFALL, through the outbox
    Note over WO: an operator approves or rejects it (UC-19)
    WO->>WF: shortfallSettled, posted or rejected, through the outbox [Temporal signal]
  else surplus
    ACT->>LED: surplus Posting, ref exchangeId:VENUE_RETURN_SURPLUS_POSTING_TRIGGERED [Kafka ledger-posting-requests]
  end
  Note over WF: goes on to the screened return in 10.4
```

| Element | Meaning |
|---|---|
| Sell-back | A Venue Order in the reverse direction, numbered after the forward Venue Orders |
| Shortfall | What the sell-back's yield leaves short of the swept amount, written off to `LOSSES` only after approval (ADR-0031) |

**Narrative.** After a payout that cannot land, or a part conversion, an operator orders a `RETURN`. The order, its operator action and the Workflow signal commit together (ADR-0026). The Workflow sells the bought Asset back for the Asset sent and posts each sell-back. A shortfall becomes a pending write-off. Its approval or rejection signals the Workflow. A surplus is posted. The Guest then gets the whole swept amount back. A part filled, rejected or timed-out sell-back stops in `VENUE_SELL_BACK_FAILED` for an operator's retry.

## 10.4 Screened return from the Venue

```mermaid
sequenceDiagram
  autonumber
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant SCR as Screening Consumers
  participant WX as Withdrawal Executor
  participant BN as Binance
  participant RC as Result Consumers
  participant LED as Posting Consumer

  WF->>ACT: request the return's screening [Temporal Activity]
  alt Refund Address on file
    ACT->>SCR: AddressScreeningRequest, ref exchangeId:REFUND_SCREENING_TRIGGERED:n [Kafka compliance-address-screening-requests]
    SCR->>RC: AddressScreeningDecision [Kafka compliance-address-screening-results]
    RC->>WF: addressScreened [Temporal signal]
    alt proceed
      WF->>ACT: VENUE_RETURN_TRIGGERED, Status Failed [Temporal Activity]
      ACT->>WX: WithdrawCommand, swept amount, ref exchangeId:VENUE_RETURN_TRIGGERED [Kafka venue-withdraw-commands]
      WX->>BN: withdraw to the Refund Address, withdrawOrderId [HTTPS]
      WX->>RC: WithdrawalSettledEvent [Kafka venue-withdrawal-status-notifications]
      RC->>WF: payoutSettled [Temporal signal]
      WF->>ACT: VENUE_RETURN_COMPLETED, Status Refunded [Temporal Activity]
      ACT->>LED: PostingRequestedEvent, ref exchangeId:VENUE_RETURN_POSTING_TRIGGERED [Kafka ledger-posting-requests]
      LED->>RC: PostingProcessedEvent [Kafka ledger-posting-results]
      RC->>WF: depositPosted, then the cooldown (UC-11) [Temporal signal]
    else hold, refuse or timeout
      WF->>ACT: REFUND_SCREENING_FAILED, coins stay at the Venue [Temporal Activity]
    end
  else no Refund Address
    ACT-->>WF: VENUE_RETURN_ADDRESS_MISSING, Status Refund Pending
    Note over WF: no holding move and no deadline, a Guest address is held for an operator
  end
```

| Element | Meaning |
|---|---|
| `payoutSettled` | The return's withdrawal result reaches the Workflow on the payout's signal |
| `withdrawOrderId` | venue-service's last guard against a second withdrawal (ADR-0022) |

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
