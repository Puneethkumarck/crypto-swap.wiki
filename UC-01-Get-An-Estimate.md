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

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant FORM as Exchange Form
  participant GAPI as Guest API
  participant EST as Estimator
  participant VAPI as Internal Venue API
  participant BA as Binance Adapter
  participant BN as Binance

  G->>FORM: open the form, pick send and receive Assets
  FORM->>GAPI: GET /v1/guest/assets and /v1/guest/pairs [HTTPS]
  GAPI-->>FORM: 4 Assets with network and decimals, 12 pairs, no Venue call
  FORM->>GAPI: GET /v1/guest/limits send receive [HTTPS]
  GAPI-->>FORM: LimitsResponse minimum and maximum, from the same venue terms read as steps 10 to 14
  loop each time the Guest changes the amount or side
    G->>FORM: type an amount on the send or receive side
    FORM->>GAPI: GET /v1/guest/estimates send receive side amount [HTTPS]
    GAPI->>GAPI: check pair, side and Asset decimals, refuse with 400 before any Venue call
    GAPI->>EST: estimate pair and entered amount
    EST->>VAPI: GET /internal/v1/quotes send receive [HTTP, Service Clients]
    VAPI->>BA: market pair and withdrawal fee of the receive Asset
    BA->>BN: GET /api/v3/ticker/price, /api/v3/exchangeInfo, /sapi/v1/asset/tradeFee, /sapi/v1/capital/config/getall [HTTPS]
    BN-->>BA: price, LOT_SIZE and NOTIONAL limits, fee rate, withdrawal fee
    VAPI-->>EST: VenueQuoteResponse price, Venue fee rate, Venue minimum and maximum, network fee
    EST->>EST: Pricing with the Margin, minimum covers the network fee, receive rounded down
    alt amount within the limits
      GAPI-->>FORM: 200 EstimateResponse send amount, receive amount, minimum, maximum
      FORM-->>G: Estimate shown as probable, not guaranteed
    else outside the limits or a malformed amount
      GAPI-->>FORM: 400 with its CSW-EXC code, no amount
    else Venue unavailable, venue-service 5xx, unreachable or past its 10 s budget
      GAPI-->>FORM: 503 CSW-EXC-0012, the Guest may retry
    else venue-service 4xx or an answer that is not usable
      GAPI-->>FORM: 500 CSW-EXC-0500, logged at ERROR
    end
  end
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: HTTP request or in-process call |
| `-->>` | Reply |
| `[HTTPS]` | From the Guest's browser through the ingress, one origin with the website (ADR-0023) |
| `[HTTP, Service Clients]` | exchange-service's OpenFeign client to an `/internal/v1/**` route, admitted by the private network (ADR-0017) |
| Self-call | Work inside one component, no message leaves it |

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
