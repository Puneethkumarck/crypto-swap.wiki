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

![UC-08: Venue Orders sell the swept deposit until no tradable remainder is left, as 18 numbered steps](img/uc08_convert_on_the_venue.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply, or an asynchronous message: a Kafka event or a Temporal signal |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Kafka topic in a step | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). venue-service topics may carry a `RESOURCE_NAME_PREFIX` |
| `n` | The Venue Order number, part of its reference |
| Claim | `claimed_until`, committed before Binance is asked, as ADR-0022 asks of every vendor call that changes the world |

| Step | Detail |
|---|---|
| 1 | Temporal Activity |
| 2 | Stage `VENUE_ORDER_TRIGGERED`, Venue Order n kept, and an outbox row for `PlaceVenueOrderCommand` with reference `exchangeId:VENUE_ORDER_TRIGGERED:n`, in the same MySQL transaction |
| 3 | `ResultWait` with `EXCHANGE_VENUE_ORDER_TIMEOUT`, 30 min |
| 4 | Kafka `venue-place-order-commands`, key `exchangeId`: the amount to sell and the receive Asset |
| 5 | The Venue Order is recorded once per reference and a claim is committed |
| 6 | `GET /api/v3/order` by client order ID (HTTPS) |
| 8 | `POST /api/v3/order` MARKET with `newClientOrderId`, `FULL` answer (HTTPS) |
| 10 | `GET /api/v3/myTrades` for the Venue Order's fills and fees, when needed (HTTPS) |
| 11 | Venue Order `COMPLETED` or `FAILED` and a `VenueOrderSettledEvent` (sold, proceeds, fee, tradable remainder), in the same MySQL transaction |
| 12 | Kafka `venue-venue-order-status-notifications`, key `exchangeId` |
| 13 | Temporal signal `venueOrderSettled` with the reference |
| 15 | Stage `VENUE_ORDER_COMPLETED`; the conversion step says whether to post and whether to re-price |
| 16 | As in UC-21, reference `exchangeId:VENUE_ORDER_POSTING_TRIGGERED:n` |
| 17–18 | Run when Venue Order n plus 1 would pass `EXCHANGE_MAX_VENUE_ORDERS`, 5. Step 18: Stage `VENUE_ORDER_FAILED`, logged at ERROR, delayed. `RETRY` places one more Venue Order for the remainder |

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
