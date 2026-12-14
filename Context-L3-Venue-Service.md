# Level 3: venue-service components

**Reader:** developers changing venue-service. **Question:** which component of venue-service does what, and how does data move between exchange-service, Kafka and Binance?

venue-service wraps the Venue, Binance in v1, and holds its credentials ([ADR-0001](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0001-own-exchange-and-execution.md), [ADR-0002](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0002-transfer-deposit-to-venue-per-exchange.md)). exchange-service never reaches the Venue itself. Paths below are relative to `venue-service/venue-service/src/main/java/com/cryptoswap/venue/`.

![venue-service components in five hexagonal layers: callers (exchange-service, Kafka command topics), inbound adapters (Internal Venue API, consumers and poll jobs), domain (Deposit Watch, Venue Order Executor, Withdrawal Executor), outbound adapters (Binance Adapter, Venue Outbox), dependencies (Binance, the venue_service database, Kafka status topics)](img/ctx_l3_venue_service.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Box in the middle layers | A component of venue-service; the type line starts with its ID (V1–V6) from [component-map.md](Context-Component-Map). The Consumers and poll jobs box is not a component: it is the consumer and job parts of V2, V3 and V4, drawn in the inbound layer where their packages (`application/stream`, `application/job`) sit |
| Kafka at the top and at the bottom | The topics the service reads sit with the callers; the topics it writes, which exchange-service reads, sit with the dependencies |
| Database box | The service's own database: only this service touches it |
| `HTTP /internal` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `Kafka` | Asynchronous event; venue-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)). Topic names take the optional `RESOURCE_NAME_PREFIX`. |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | V1 Internal Venue API → exchange-service | Venue terms: price, limits, fees, network fee; funding address. exchange-service asks; the data moves from V1 | HTTP `/internal` |
| 2 | V5 Binance Adapter → V1 | Prices, limits, fees; deposit address | in process |
| 3 | exchange-service → venue command topics | `WatchDepositCommand`, `PlaceVenueOrderCommand`, `WithdrawCommand` on `venue-watch-deposit-commands`, `venue-place-order-commands`, `venue-withdraw-commands` | Kafka |
| 4 | Command topics → V2 Deposit Watch | `WatchDepositCommand` | Kafka |
| 5 | Command topics → V3 Venue Order Executor | `PlaceVenueOrderCommand` | Kafka |
| 6 | Command topics → V4 Withdrawal Executor | `WithdrawCommand` | Kafka |
| 7 | V5 → V2 | Deposit history | in process |
| 8 | V3 → V5 | Venue Order under a committed claim | in process |
| 9 | V5 → V3 | Fills, Venue fee, Venue Order reference | in process |
| 10 | V4 → V5 | Withdrawal under a committed claim | in process |
| 11 | V5 → V4 | Withdrawal status, transaction hash, fee | in process |
| 12 | V5 ↔ Binance | Out: signed requests. Back: prices, Venue Order fills, deposit history, withdrawal status | HTTPS |
| 13 | V2 → V6 Venue Outbox | Deposit credited | in process |
| 14 | V3 → V6 | Venue Order settled | in process |
| 15 | V4 → V6 | Withdrawal settled | in process |
| 16 | V6 → venue status topics | `DepositCreditedEvent`, `VenueOrderSettledEvent`, `WithdrawalSettledEvent` on `venue-deposit-watch-status-notifications`, `venue-venue-order-status-notifications`, `venue-withdrawal-status-notifications` | Kafka |
| 17 | Status topics → exchange-service | Credits, fills, withdrawals | Kafka |
| 18 | V2, V3, V4 — venue_service | Deposit watches, Venue Orders, withdrawals and claims | MySQL |

## Narrative

Follow **one Exchange's coins on the Venue**. For an Estimate, exchange-service reads `GET /internal/v1/quotes`; the Internal Venue API (V1) answers with Binance's current price, limits and fees and the current network fee. Before the sweep, exchange-service reads the funding address for the Asset from `GET /internal/v1/funding-addresses`. Once custody-service has sent the sweep, a `WatchDepositCommand` asks the Deposit Watch (V2) to report the credit. V2 records a watch and its poll job reads Binance's deposit history until the credit comes, however late; a watch counts only its own failures ([ADR-0021](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0021-deposit-watch-counts-only-its-own-failures.md)). Then a `PlaceVenueOrderCommand` reaches the Venue Order Executor (V3). V3 commits a claim for the reference, places the Venue Order once and reports the filled amount, proceeds, Venue fee and the Venue's reference for the Venue Order ([ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md)). Finally a `WithdrawCommand` reaches the Withdrawal Executor (V4). V4 withdraws to the Recipient Address at most once and its poll job follows the withdrawal to confirmation. Each result leaves through the Venue Outbox (V6) and reaches the Exchange Workflow as a signal.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| V1 Internal Venue API | Component | observed | `application/controller/{quote,funding}`, `domain/quote`, `domain/funding`; routes `VenueRoutes.QUOTES` = `/internal/v1/quotes`, `VenueRoutes.FUNDING_ADDRESSES` = `/internal/v1/funding-addresses` |
| V2 Deposit Watch | Component | observed | `domain/depositwatch`, `application/stream/WatchDepositConsumer.java`, `application/job/DepositCreditPollJob.java` |
| V3 Venue Order Executor | Component | observed | `domain/venueorder`, `application/stream/PlaceVenueOrderConsumer.java` |
| V4 Withdrawal Executor | Component | observed | `domain/withdrawal`, `application/stream/WithdrawConsumer.java`, `application/job/WithdrawalConfirmationPollJob.java` |
| V5 Binance Adapter | Component | observed | `infrastructure/client/binance` (`BinanceVenueAdapter`, `BinanceWalletAdapter`, `BinanceOrderAdapter`, `BinanceWithdrawalAdapter`) |
| V6 Venue Outbox | Component | observed | `infrastructure/stream` |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
