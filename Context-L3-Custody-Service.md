# Level 3: custody-service components

**Reader:** developers changing custody-service. **Question:** which component of custody-service does what, and how does data move between exchange-service, Kafka and BitGo?

custody-service holds our access to BitGo, the custody vendor that holds the keys ([ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md)). Nothing else in crypto-swap reaches BitGo or its credentials. Paths below are relative to `custody-service/custody-service/src/main/java/com/cryptoswap/custody/`.

![custody-service components in five hexagonal layers: callers (exchange-service, Kafka request topics, the Ingress), inbound adapters (Internal Custody API, consumers, Custody Jobs, BitGo Webhook Receiver), domain (Deposit Address Pool, Transfer Executor, Deposit Tracker), outbound adapters (BitGo Wallet Adapter, Custody Outbox), dependencies (BitGo, the custody_service database, Kafka result topics)](img/ctx_l3_custody_service.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |
| Box in the middle layers | A component of custody-service; the type line starts with its ID (C1–C8) from [component-map.md](Context-Component-Map). The Consumers box is not a component: it is the Kafka consumer parts of C3 and C5, drawn in the inbound layer where their package (`application/stream`) sits |
| Kafka at the top and at the bottom | The topics the service reads sit with the callers; the topics it writes, which exchange-service reads, sit with the dependencies |
| Database box | The service's own database: only this service touches it |
| `route assumed` | A flow stated in an ADR but not found in a deployment config; see the elements table |
| `HTTP /internal` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `Kafka` | Asynchronous event; custody-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)) |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | exchange-service ↔ C1 Internal Custody API | Out: Exchange ID, address to validate, Asset. Back: Deposit Address, validation result, network-fee estimate | HTTP `/internal` |
| 2 | C1 → C3 Deposit Address Pool | Reservation for an Exchange ID | in process |
| 3 | C1 → C6 BitGo Wallet Adapter | Address to verify, Asset for a fee estimate | in process |
| 4 | exchange-service → custody request topics | `RequestTransferCommand`, `ReleaseDepositAddressCommand` on `custody.transfer-requests.v1`, `custody.deposit-address-releases.v1` | Kafka |
| 5 | Request topics → C3 | `ReleaseDepositAddressCommand` | Kafka |
| 6 | Request topics → C5 Transfer Executor | `RequestTransferCommand` | Kafka |
| 7 | BitGo → Ingress | Transfer webhook | HTTPS |
| 8 | Ingress → C2 BitGo Webhook Receiver | `/webhooks/bitgo/transfers` (assumed) | HTTP |
| 9 | C2 → C4 Deposit Tracker | Raw body and signature header | in process |
| 10 | C6 → C4 | Transfer details | in process |
| 11 | C4 → C5 | Outgoing send seen | in process |
| 12 | C3 → C6 | New address request | in process |
| 13 | C5 → C6 | Send under a committed claim | in process |
| 14 | C6 ↔ BitGo | Out: address, send, webhook and look-up requests. Back: addresses, transfers, fee estimates | HTTPS via BitGo Express |
| 15 | C7 Custody Jobs → C4 | Webhook reconciliation | in process |
| 16 | C7 → C5 | Overdue confirmation check | in process |
| 17 | C4 → C8 Custody Outbox | Deposit and dropped notifications | in process |
| 18 | C5 → C8 | Transfer settled | in process |
| 19 | C8 → custody result topics | `DepositNotification`, `DepositDroppedNotification`, `TransferSettledEvent` on `custody.deposit-notifications.v1`, `custody.deposit-dropped-notifications.v1`, `custody.transfer-results.v1` | Kafka |
| 20 | Result topics → exchange-service | Deposit and transfer results | Kafka |
| 21 | C3, C4, C5 — custody_service | Pool slots, deposits, transfers and claims | MySQL |

## Narrative

Follow **a deposit**. When exchange-service creates an Exchange, it calls `PUT /internal/v1/exchanges/{exchangeId}/deposit-address`; the Deposit Address Pool (C3) reserves a slot for that Exchange ID, asking BitGo for a new address only when the pool must grow ([ADR-0020](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0020-pool-slot-is-not-an-aggregate-yet.md)). The Guest sends coins. BitGo calls the webhook, which the ingress forwards to the BitGo Webhook Receiver (C2). C2 checks nothing itself: it passes the raw body and the signature header to the Deposit Tracker (C4), which checks the signature and treats the body only as a hint ([ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md)). C4 then fetches the transfer from BitGo through the BitGo Wallet Adapter (C6). An incoming transfer becomes a deposit record and a `DepositNotification`; one already notified that the chain drops becomes a `DepositDroppedNotification`. An outgoing transfer is passed to the Transfer Executor (C5) as the confirmation of a send. Both go out through the Custody Outbox (C8). Later, exchange-service asks for the sweep with a `RequestTransferCommand`. C5 commits a claim for the request's reference before it calls BitGo, so a redelivery never sends twice ([ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md)). It reports one `TransferSettledEvent` once the send is confirmed or fails. When the Exchange's cooldown ends, a `ReleaseDepositAddressCommand` returns the slot to the pool ([ADR-0029](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0029-the-deposit-address-release-asks-for-no-result.md)). Custody Jobs (C7) have C4 make sure BitGo holds one webhook per confirmation threshold on each wallet, and log an alert for sends whose confirmation is overdue.

## Elements

| Element | Type | State | Source |
|---|---|---|---|
| C1 Internal Custody API | Component | observed | `application/controller/{depositaddress,address,networkfee}`, `domain/address`, `domain/transfer/NetworkFeeQueryHandler.java` |
| C2 BitGo Webhook Receiver | Component | observed | `application/controller/webhook/BitGoWebhookController.java`; path from `BitGoProperties.TRANSFER_WEBHOOK_PATH` |
| C3 Deposit Address Pool | Component | observed | `domain/depositaddress`, `application/stream/ReleaseDepositAddressConsumer.java` |
| C4 Deposit Tracker | Component | observed | `domain/deposit`, `domain/webhook/TransferNoticeService.java` (checks the signature, routes a `Receive` to deposits and a `Send` to transfer confirmation), `domain/webhook/TransferWebhookService.java` (keeps the webhooks registered) |
| C5 Transfer Executor | Component | observed | `domain/transfer`, `application/stream/RequestTransferConsumer.java` |
| C6 BitGo Wallet Adapter | Component | observed | `infrastructure/client/bitgo` |
| C7 Custody Jobs | Component | observed | `application/job/TransferWebhookReconciliationJob.java`, `TransferConfirmationOverdueJob.java` |
| C8 Custody Outbox | Component | observed | `infrastructure/stream` |
| Ingress forwarding `/webhooks/bitgo/**` to C2 | Data flow | assumed | Stated in ADR-0017. The local `local/proxy/nginx.conf` forwards only `/v1/` and `/`; in the sandbox BitGo reaches port 8071 directly through a tunnel (`local/README.md`). |
| `GET /internal/v1/deposit-address-pools/{asset}` (pool level) | Route | observed, no caller | Served by C1; exchange-service's client has the method but no main code calls it |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
