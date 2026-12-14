# UC-08 Convert on the Venue

**Goal:** sell the swept deposit for the receive Asset with one or more Venue Orders, re-pricing any tradable remainder, and record each fill in the Ledger.

| | |
|---|---|
| Primary actor | Exchange Workflow (system) |
| Secondary actors | Binance (Venue), Operator (on a stop) |
| Trigger | The sweep's Posting is recorded (UC-07) |
| Preconditions | The deposit is credited at the Venue; the Exchange is in `SWEEP_POSTING_COMPLETED`. |
| Specs | [exchange-conversion](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-conversion/spec.md), [venue-orders](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-orders/spec.md) |
| ADRs | [ADR-0001](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0001-own-exchange-and-execution.md), [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md) |

## Sequence

```mermaid
sequenceDiagram
  autonumber
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant OUT as Exchange Outbox
  participant VOX as Venue Order Executor
  participant VOUT as Venue Outbox
  participant RC as Result Consumers
  participant BN as Binance

  loop Venue Order n from 1, while a tradable remainder is left
    WF->>ACT: requestVenueOrder n [Temporal Activity]
    ACT->>OUT: Stage VENUE_ORDER_TRIGGERED, Venue Order n kept, PlaceVenueOrderCommand reference exchangeId:VENUE_ORDER_TRIGGERED:n [outbox row, same MySQL transaction]
    ACT-->>WF: ResultWait with EXCHANGE_VENUE_ORDER_TIMEOUT, 30 min
    OUT-->>VOX: PlaceVenueOrderCommand amount to sell, receive Asset, key exchangeId [Kafka venue-place-order-commands]
    VOX->>VOX: record the Venue Order once per reference, commit a claim
    opt a placement was attempted by an earlier delivery
      VOX->>BN: GET /api/v3/order by client order ID [HTTPS]
      Note over VOX,BN: Found: settle from it. Not found: left in flight, never placed again.
    end
    VOX->>VOX: commit the placement attempt
    VOX->>BN: POST /api/v3/order MARKET with newClientOrderId, FULL answer [HTTPS]
    BN-->>VOX: filled, part filled, or refused
    VOX->>BN: GET /api/v3/myTrades for the Venue Order's fills and fees when needed [HTTPS]
    VOX->>VOUT: Venue Order COMPLETED or FAILED, VenueOrderSettledEvent sold, proceeds, fee, tradable remainder [same MySQL transaction]
    VOUT-->>RC: VenueOrderSettledEvent key exchangeId [Kafka venue-venue-order-status-notifications]
    RC-->>WF: signal venueOrderSettled reference [Temporal]
    WF->>ACT: applyVenueOrder n
    ACT-->>WF: Stage VENUE_ORDER_COMPLETED, conversion step says whether to post and whether to re-price
    opt the Venue Order sold something or left an unsellable leftover
      WF->>ACT: requestVenueOrderPosting n, as in UC-21
      Note over WF,ACT: Sold and proceeds between OWED_TO_GUESTS and VENUE,<br/>fee to VENUE_FEES, leftover to MARGIN, reference exchangeId:VENUE_ORDER_POSTING_TRIGGERED:n
    end
  end
  Note over WF: No tradable remainder: the conversion is over and the payout is requested (UC-09).
  opt Venue Order n plus 1 would pass EXCHANGE_MAX_VENUE_ORDERS, 5
    WF->>ACT: requestVenueOrder answers no wait
    ACT->>ACT: Stage VENUE_ORDER_FAILED, logged at ERROR, delayed
    Note over WF: Waits for an operator's recoveryOrdered signal: RETRY places one more Venue Order for the remainder, RETURN sells back and returns.
  end
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: Temporal Activity, HTTP request or in-process call |
| `-->>` | Reply, or an asynchronous message: a Kafka event or a Temporal signal |
| `[Kafka topic]` | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). venue-service topics may carry a `RESOURCE_NAME_PREFIX`. |
| `n` | The Venue Order number, part of its reference |
| Claim | `claimed_until`, committed before Binance is asked, as ADR-0022 asks of every vendor call that changes the world |

## Narrative

Venue Order 1 sells the amount credited at the Venue. An Activity records it on the Exchange and publishes a `PlaceVenueOrderCommand` in one transaction, under the reference `exchangeId:VENUE_ORDER_TRIGGERED:1`. The Venue Order Executor records the Venue Order once per reference and commits a claim and the placement attempt before it calls Binance. It places a MARKET Venue Order on Binance with the client order ID, so a redelivery after a crash looks it up instead of placing it twice. The fill gives what was sold, the proceeds, the Venue fee and the tradable remainder: what a further Venue Order can still sell above Binance's step size. The result reaches the Workflow as a `venueOrderSettled` signal. The fill is posted to the Ledger, with any leftover finer than the step taken as Margin. A tradable remainder is re-priced with Venue Order n plus 1, which sells that remainder alone. The Status stays Exchanging throughout.

## Alternate and error flows

- **Refused Venue Order.** Binance refuses, or the amount is below one step: `VenueOrderSettledEvent` FAILED with the reason. The Exchange stops in `VENUE_ORDER_FAILED` with nothing posted. An operator's retry places the next Venue Order number for the same amount, or RETURN sends the deposit back from the Venue.
- **Unknown outcome.** Placement not taken, or Binance unavailable: the Venue Order stays in flight and the consumer retries; bounded retries end in the dead-letter topic. An outcome is never guessed.
- **Timeout.** No result in 30 min: `VENUE_ORDER_FAILED`. The operator's retry repeats the same reference; a late result is still applied.
- **Posting refused or timed out.** `VENUE_ORDER_POSTING_FAILED`, delayed, for an operator (UC-21).
- **Cap reached.** At the cap (5 by default, between 1 and 99) with a tradable remainder left, the Exchange stops in `VENUE_ORDER_FAILED`. The Workflow waits for an operator and does not complete; a retry places one Venue Order past the cap.
- **Return or sell-back.** From a stop an operator can choose RETURN: the deposit comes back from the Venue (not converted) or is sold back first (part converted), with the Refund Address screened again before the withdrawal.

## Postconditions

- Every Venue Order has a result, the fills are in the Ledger, and the Exchange is in `VENUE_ORDER_COMPLETED` or `VENUE_ORDER_POSTING_COMPLETED` with no tradable remainder. The payout follows (UC-09).
- Or the Exchange is stopped in `VENUE_ORDER_FAILED` or `VENUE_ORDER_POSTING_FAILED` for an operator (UC-18).

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`convert`, `postVenueOrder`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/VenueOrderActivitiesImpl.java`, `VenueOrderPostingActivitiesImpl.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java` (`requestVenueOrder`, `stopAtVenueOrderCap`, `applyVenueOrder`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/stream/mapper/ExchangeEventMapper.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/stream/VenueOrderResultConsumer.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/domain/venueorder/VenueOrderService.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/infrastructure/client/binance/BinanceOrderAdapter.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/infrastructure/stream/OutboxEventPublisher.java`
- Business tests: `ExchangeConversionBusinessTest` (`shouldRecordAPartFillWithItsStepLeftoverAsMarginAndSellTheTradableRemainder`, `shouldEndTheConversionOnceNothingIsLeftToSellAndRequestThePayout`, `shouldAnswerDelayedAndPostNothingWhenTheOrderFails`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
