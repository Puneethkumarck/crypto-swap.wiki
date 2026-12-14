# Level 3: venue-service components

**Reader:** developers changing venue-service. **Question:** which component of venue-service does what, and how does data move between exchange-service, Kafka and Binance?

venue-service wraps the Venue, Binance in v1, and holds its credentials ([ADR-0001](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0001-own-exchange-and-execution.md), [ADR-0002](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0002-transfer-deposit-to-venue-per-exchange.md)). exchange-service never reaches the Venue itself. Paths below are relative to `venue-service/venue-service/src/main/java/com/cryptoswap/venue/`.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  EX["exchange-service<br/>[Container: Spring Boot]<br/>Estimator, Exchange Workflow"]:::container
  KIN[("venue command topics<br/>[Topic: Kafka]<br/>venue-watch-deposit-commands, venue-place-order-commands, venue-withdraw-commands")]:::store
  KOUT[("venue status topics<br/>[Topic: Kafka]<br/>venue-deposit-watch-status-notifications, venue-venue-order-status-notifications, venue-withdrawal-status-notifications")]:::store
  BN["Binance<br/>[External system: Venue]<br/>Prices, Venue Orders, withdrawals"]:::external

  subgraph VES["venue-service [Container: Spring Boot]"]
    V1["Internal Venue API<br/>[Component: REST controller]<br/>Venue terms, funding addresses"]:::component
    V2["Deposit Watch<br/>[Component: domain + job]<br/>Watches the Venue for a swept deposit to be credited"]:::component
    V3["Venue Order Executor<br/>[Component: domain + consumer]<br/>Places and follows Venue Orders under a claim"]:::component
    V4["Withdrawal Executor<br/>[Component: domain + consumer + job]<br/>Withdraws to the Recipient Address, follows to confirmation"]:::component
    V5["Binance Adapter<br/>[Component: HTTP client]<br/>Binance REST calls"]:::component
    V6["Venue Outbox<br/>[Component: transactional outbox]<br/>Publishes settled events"]:::component
  end

  DBV[("venue_service<br/>[Store: MySQL]<br/>Deposit watches, Venue Orders, withdrawals and claims")]:::store

  V1 -- "Venue terms: price, limits, fees, network fee; funding address [HTTP /internal]" --> EX
  V5 -- "Prices, limits, fees; deposit address" --> V1
  EX -- "WatchDepositCommand, PlaceVenueOrderCommand, WithdrawCommand [Kafka]" --> KIN
  KIN -- "WatchDepositCommand [Kafka]" --> V2
  KIN -- "PlaceVenueOrderCommand [Kafka]" --> V3
  KIN -- "WithdrawCommand [Kafka]" --> V4
  V5 -- "Deposit history" --> V2
  V3 -- "Venue Order under a committed claim" --> V5
  V5 -- "Fills, Venue fee, Venue Order reference" --> V3
  V4 -- "Withdrawal under a committed claim" --> V5
  V5 -- "Withdrawal status, transaction hash, fee" --> V4
  V5 <-- "Signed requests / prices, Venue Order fills, deposit history, withdrawal status [HTTPS]" --> BN
  V2 -- "Deposit credited" --> V6
  V3 -- "Venue Order settled" --> V6
  V4 -- "Withdrawal settled" --> V6
  V6 -- "DepositCreditedEvent, VenueOrderSettledEvent, WithdrawalSettledEvent [Kafka]" --> KOUT
  KOUT -- "Credits, fills, withdrawals [Kafka]" --> EX
  V2 --- DBV
  V3 --- DBV
  V4 --- DBV
```

| Shape / style | Meaning |
|---|---|
| Rectangle, teal | Component of venue-service |
| Rectangle, blue | Neighbouring container we build |
| Cylinder, green | Kafka topics, or the service's own database (undirected line: only this service touches it) |
| Rectangle, dashed border | External system |
| Box titled `venue-service [Container]` | The container; nesting means *contains* |
| Solid arrow | Data flow, pointing the way the data moves; a read is drawn from the element that answers |
| Two-headed arrow | Both directions; the label reads `out / in` from the left-hand element |
| `[HTTP /internal]` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `[Kafka]` | Asynchronous event; venue-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)). Topic names take the optional `RESOURCE_NAME_PREFIX`. |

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
