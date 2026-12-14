# Level 3: custody-service components

**Reader:** developers changing custody-service. **Question:** which component of custody-service does what, and how does data move between exchange-service, Kafka and BitGo?

custody-service holds our access to BitGo, the custody vendor that holds the keys ([ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md)). Nothing else in crypto-swap reaches BitGo or its credentials. Paths below are relative to `custody-service/custody-service/src/main/java/com/cryptoswap/custody/`.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  EX["exchange-service<br/>[Container: Spring Boot]<br/>Guest and Ops APIs, Exchange Workflow"]:::container
  ING["Ingress<br/>[Container: platform, nginx locally]<br/>One origin; forwards only public routes"]:::infra
  KIN[("custody request topics<br/>[Topic: Kafka]<br/>custody.transfer-requests.v1, custody.deposit-address-releases.v1")]:::store
  KOUT[("custody result topics<br/>[Topic: Kafka]<br/>custody.deposit-notifications.v1, custody.deposit-dropped-notifications.v1, custody.transfer-results.v1")]:::store
  BG["BitGo<br/>[External system: custody vendor]<br/>Holds keys, Deposit Addresses, sends"]:::external

  subgraph CUS["custody-service [Container: Spring Boot]"]
    C1["Internal Custody API<br/>[Component: REST controller]<br/>Reserve Deposit Address, pool level, address validation, network fees"]:::component
    C2["BitGo Webhook Receiver<br/>[Component: REST controller]<br/>/webhooks/bitgo/transfers; passes the raw body and signature on to C4"]:::component
    C3["Deposit Address Pool<br/>[Component: domain + consumer]<br/>Slots per Asset, reservation claim, cooldown, release"]:::component
    C4["Deposit Tracker<br/>[Component: domain]<br/>Checks the webhook signature, fetches the transfer, emits deposit and dropped notifications; keeps webhooks registered"]:::component
    C5["Transfer Executor<br/>[Component: domain + consumer]<br/>Sends sweeps, refunds and returns under a claim"]:::component
    C6["BitGo Wallet Adapter<br/>[Component: HTTP client]<br/>BitGo Express calls"]:::component
    C7["Custody Jobs<br/>[Component: scheduled jobs]<br/>Webhook reconciliation, overdue-confirmation alert"]:::component
    C8["Custody Outbox<br/>[Component: transactional outbox]<br/>Publishes deposit and transfer events"]:::component
  end

  DBC[("custody_service<br/>[Store: MySQL]<br/>Pool slots, deposits, transfers and claims")]:::store

  EX <-- "Exchange ID, address to validate, Asset / Deposit Address, validation result, network-fee estimate [HTTP /internal]" --> C1
  C1 -- "Reservation for an Exchange ID" --> C3
  C1 -- "Address to verify, Asset for a fee estimate" --> C6
  EX -- "RequestTransferCommand, ReleaseDepositAddressCommand [Kafka]" --> KIN
  KIN -- "ReleaseDepositAddressCommand [Kafka]" --> C3
  KIN -- "RequestTransferCommand [Kafka]" --> C5
  BG -- "Transfer webhook [HTTPS]" --> ING
  ING -- "/webhooks/bitgo/transfers [HTTP] (assumed)" --> C2
  C2 -- "Raw body and signature header" --> C4
  C6 -- "Transfer details" --> C4
  C4 -- "Outgoing send seen" --> C5
  C3 -- "New address request" --> C6
  C5 -- "Send under a committed claim" --> C6
  C6 <-- "Address, send, webhook and look-up requests / addresses, transfers, fee estimates [HTTPS via BitGo Express]" --> BG
  C7 -- "Webhook reconciliation" --> C4
  C7 -- "Overdue confirmation check" --> C5
  C4 -- "Deposit and dropped notifications" --> C8
  C5 -- "Transfer settled" --> C8
  C8 -- "DepositNotification, DepositDroppedNotification, TransferSettledEvent [Kafka]" --> KOUT
  KOUT -- "Deposit and transfer results [Kafka]" --> EX
  C3 --- DBC
  C4 --- DBC
  C5 --- DBC
```

| Shape / style | Meaning |
|---|---|
| Rectangle, teal | Component of custody-service |
| Rectangle, blue | Neighbouring container we build |
| Amber | Platform container (ingress) |
| Cylinder, green | Kafka topics, or the service's own database (undirected line: only this service touches it) |
| Rectangle, dashed border | External system |
| Box titled `custody-service [Container]` | The container; nesting means *contains* |
| Solid arrow | Data flow, pointing the way the data moves |
| Two-headed arrow | Both directions; the label reads `out / in` from the left-hand element |
| `[HTTP /internal]` | Synchronous call under `/internal/v1/**` ([ADR-0017](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0017-internal-routes-behind-the-network.md)) |
| `[Kafka]` | Asynchronous event; custody-service publishes only through its outbox ([ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md)) |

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
