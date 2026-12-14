# UC-01 Get an Estimate

**Goal:** show a Guest what they will probably receive for an amount of one Asset, with the pair's minimum and maximum, from the Venue's current terms.

| | |
|---|---|
| Primary actor | Guest |
| Secondary actors | Binance (Venue) |
| Trigger | The Guest opens the Exchange Form, picks a pair or types an amount on either side |
| Preconditions | None. The routes are public and need no credential (ADR-0012). The Margin is configured (`ESTIMATE_MARGIN`). |
| Specs | [guest-estimate](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/guest-estimate/spec.md), [venue-quote](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-quote/spec.md), [exchange-form](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-form/spec.md), [website](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/website/spec.md) |
| ADRs | [ADR-0003](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0003-floating-rates-only-in-v1.md), [ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md), [ADR-0013](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0013-crypto-amounts-beside-fiat-money.md), [ADR-0019](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0019-vendor-failures-answer-503-or-500.md) |

## Sequence

![UC-01: the Guest gets an Estimate, as 20 numbered steps](img/uc01_get_an_estimate.svg)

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
| 1 | The Guest picks the send and receive Assets |
| 2–3 | `GET /v1/guest/assets` and `GET /v1/guest/pairs`; 4 Assets with network and decimals, 12 pairs, no Venue call |
| 2, 4, 7 | HTTPS from the Guest's browser through the ingress, one origin with the website (ADR-0023) |
| 4–5 | `GET /v1/guest/limits` with send and receive; `LimitsResponse` minimum and maximum, from the same venue terms read as steps 10 to 14 |
| 6 | An amount on the send or receive side |
| 7 | `GET /v1/guest/estimates` with send, receive, side and amount |
| 8 | Pair, side and Asset decimals are checked; a bad request is refused with 400 before any Venue call |
| 10 | `GET /internal/v1/quotes` with send and receive, over HTTP: exchange-service's Service Clients, its OpenFeign client to an `/internal/v1/**` route, admitted by the private network (ADR-0017) |
| 11 | The market pair, and the withdrawal fee of the receive Asset |
| 12 | HTTPS: `GET /api/v3/ticker/price`, `/api/v3/exchangeInfo`, `/sapi/v1/asset/tradeFee`, `/sapi/v1/capital/config/getall` |
| 13 | Price, `LOT_SIZE` and `NOTIONAL` limits, fee rate, withdrawal fee |
| 14 | `VenueQuoteResponse`: price, Venue fee rate, Venue minimum and maximum, network fee |
| 15 | `Pricing` with the Margin; the minimum covers the network fee; the receive amount is rounded down |
| 16–17 | 200 `EstimateResponse`: send amount, receive amount, minimum, maximum. The form shows it as probable, not guaranteed |
| 18 | Outside the limits or a malformed amount: 400 with its `CSW-EXC` code |
| 19 | Venue unavailable, venue-service 5xx, unreachable or past its 10 s budget: 503 `CSW-EXC-0012` |
| 20 | venue-service 4xx or an answer that is not usable: 500 `CSW-EXC-0500` |

## Narrative

The Exchange Form lists the Assets and pairs from the Guest API, which answers them from code and asks no one. For the limits and for every Estimate, the Estimator asks venue-service for the pair's current venue terms. venue-service's Binance Adapter reads the price, the lot and notional limits and the trade fee of the market, and Binance's withdrawal fee for the receive Asset on its network. That withdrawal fee is the network fee of the Estimate; the Estimator does not ask custody-service. The Estimator applies the Venue fee rate and the Margin, raises the minimum so an Estimate always covers the network fee, and rounds the receive amount down. The answer carries no fee, rate or Margin line (ADR-0003). Each amount is a decimal string with its Asset (ADR-0013).

## Alternate and error flows

- **Bad input.** Same Asset on both sides, an unknown Asset, a missing parameter, an unknown side, too many decimals: 400, and venue-service is not called.
- **Outside the limits.** Below the minimum or above the maximum on either side: 400 with no amount.
- **No amount between the limits.** When the minimum that covers the network fee is not below the Venue's maximum, the pair cannot be exchanged now: 503.
- **Binance failures.** A 5xx is tried up to three times in all, then 503. A timeout, an unreadable body, a halted market, or 429 and 418 give 503 at once. Any other Binance 4xx gives a sanitised 500 and is logged at ERROR. venue-service answers within its 10 s budget, before the client's 13 s read timeout.
- **venue-service failures.** Unreachable, 5xx or a broken-off answer: 503 `CSW-EXC-0012`. A 4xx or an answer that is not usable venue terms: 500 `CSW-EXC-0500`. No body names venue-service or Binance.

## Postconditions

- Nothing is stored. An Estimate is not a promise; creation makes a fresh one (UC-02), and the sweep checks it again (UC-06).

## Observed in

- `website/src/exchange/ExchangeForm.tsx`, `website/src/api/guest-api.ts`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/controller/guest/GuestController.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/estimate/Estimator.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/estimate/model/core/Pricing.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/client/venue/VenueServiceTermsAdapter.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/application/controller/quote/InternalQuoteController.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/domain/quote/VenueQuoteService.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/infrastructure/client/binance/BinanceVenueAdapter.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/infrastructure/client/binance/BinanceClient.java`
- Business tests: `GuestEstimateBusinessTest` (`shouldEstimateAnAmountSent`, `shouldRefuseAnAmountOutsideTheLimits`, `shouldReportAnUnavailableVenueTheGuestMayRetry`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
