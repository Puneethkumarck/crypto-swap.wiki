# Kafka event schemas

**Reader:** developers who produce or consume an event. **Question:** what does each Kafka message carry, under which key, and how does a receiver tell a new request from a redelivered one?

Each event is a Java record in a `*-service-api` module, sent as JSON. The publisher writes it to its outbox in the transaction of the change (ADR-0014). Each service's outbox handler then sends it with the outbox record key as the Kafka message key (`KafkaHeaders.KEY` in `ExchangeOutboxHandler`, `CustodyOutboxHandler`, `VenueOutboxHandler`, `LedgerOutboxHandler` and `ComplianceOutboxHandler`). So all events about one Exchange share a partition and stay in order.

Tag: every schema is `observed` in the record named. Topic names are `observed` in `CustodyTopics`, `VenueTopics` and the services' `application.yml`. venue-service and ledger-service topics carry an optional `RESOURCE_NAME_PREFIX`.

## Keys

| Key | Used when |
|---|---|
| Exchange ID (`exchange.public_id`) | Every event about an Exchange or one of its Extra deposits |
| Deposit Address | An event about a deposit no Exchange holds (`exchangeId` is null): deposit notifications, its transfers and Postings, and Write-offs with no Exchange |

## Field types

`UUID`, `String`, `int`, `BigDecimal`, `Instant` are Java types. `CryptoAmount` is venue-service's `CryptoAmountResponse(String value, Asset asset)`. Asset enums differ by service: custody-service uses `AssetCode` (`BTC`, `ETH`, `USDT_ERC20`, `USDC_ERC20`); venue, ledger and compliance APIs use `Asset` (`BTC`, `ETH`, `USDT`, `USDC`). A `?` marks a nullable field.

## custody-service events

### DepositNotification

Topic `custody.deposit-notifications.v1`. Producer: custody-service (Deposit Tracker, C4). Consumer: exchange-service (Result Consumers, E11). Key: Exchange ID, or Deposit Address when none.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID? | Exchange that held the address when first seen; null for an unassigned deposit |
| `depositAddress` | String | |
| `transferId` | String | BitGo transfer ID |
| `transactionHash` | String | |
| `confirmations` | int | Sent again each time it rises |
| `asset` | AssetCode | |
| `amount` | BigDecimal | |
| `firstSeenAt` | Instant | |

### DepositDroppedNotification

Topic `custody.deposit-dropped-notifications.v1`. Producer: custody-service (C4). Consumer: exchange-service (E11). Key: as `DepositNotification`.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID? | |
| `depositAddress` | String | |
| `transferId` | String | |
| `transactionHash` | String | |
| `asset` | AssetCode | |
| `amount` | BigDecimal | |
| `droppedAt` | Instant | BitGo reported the transfer removed, failed or replaced |

### RequestTransferCommand

Topic `custody.transfer-requests.v1`. Producer: exchange-service (Workflow Activities through the Exchange Outbox). Consumer: custody-service (Transfer Executor, C5). Key: Exchange ID, or Deposit Address for an unassigned deposit's return.

| Field | Type | Note |
|---|---|---|
| `idempotencyReference` | String, max 64 | Unique in `transfer` |
| `purpose` | TransferPurpose | `SWEEP_TO_VENUE`, `REFUND`, `MOVE_TO_HOLDING`, `REFUND_FROM_HOLDING`, `RETURN_DEPOSIT` |
| `exchangeId` | UUID? | |
| `asset` | AssetCode | |
| `amount` | BigDecimal | Positive, 20 integer and 18 fraction digits |
| `destinationAddress` | String? | Venue funding address, Refund Address, or the address an operator gave for a return |
| `depositTransferId` | String? | The deposit's BitGo transfer ID this moves |
| `depositAddress` | String? | |

### TransferSettledEvent

Topic `custody.transfer-results.v1`. Producer: custody-service (C5). Consumer: exchange-service (E11). Key: as the request.

| Field | Type | Note |
|---|---|---|
| `transferId` | UUID | `transfer.public_id` |
| `idempotencyReference` | String | Echoes the request |
| `purpose` | TransferPurpose | |
| `exchangeId` | UUID? | |
| `asset` | AssetCode | |
| `amount` | BigDecimal | |
| `destinationAddress` | String? | |
| `depositTransferId` | String? | |
| `depositAddress` | String? | |
| `outcome` | TransferOutcome | `COMPLETED` or `FAILED` |
| `vendorTransferId` | String? | |
| `transactionHash` | String? | |
| `networkFee` | BigDecimal? | |
| `networkFeeAsset` | AssetCode? | ETH for an ERC-20 transfer |
| `failureReason` | String? | |
| `settledAt` | Instant | |

### ReleaseDepositAddressCommand

Topic `custody.deposit-address-releases.v1`. Producer: exchange-service, after the cooldown. Consumer: custody-service (Deposit Address Pool, C3). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | The slot holding this Exchange ID is freed |

## venue-service events

### WatchDepositCommand

Topic `venue-watch-deposit-commands`. Producer: exchange-service. Consumer: venue-service (Deposit Watch, V2). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | |
| `idempotencyReference` | String, max 64 | Unique in `deposit_watch` |
| `asset` | Asset | |
| `transactionHash` | String | 64 hex characters, optional `0x` |

### DepositCreditedEvent

Topic `venue-deposit-watch-status-notifications`. Producer: venue-service (V2). Consumer: exchange-service (E11). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `depositWatchId` | UUID | `deposit_watch.public_id` |
| `exchangeId` | UUID | |
| `idempotencyReference` | String | |
| `asset` | Asset | |
| `transactionHash` | String | |
| `amount` | CryptoAmount | Credited on the Venue |
| `creditedAt` | Instant | |

### PlaceVenueOrderCommand

Topic `venue-place-order-commands`. Producer: exchange-service. Consumer: venue-service (Venue Order Executor, V3). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | |
| `idempotencyReference` | String, max 64 | Unique in `venue_order` |
| `sendAsset` | Asset | |
| `amount` | BigDecimal | In `sendAsset` |
| `receiveAsset` | Asset | |

### VenueOrderSettledEvent

Topic `venue-venue-order-status-notifications`. Producer: venue-service (V3). Consumer: exchange-service (E11). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `venueOrderId` | UUID | `venue_order.public_id` |
| `exchangeId` | UUID | |
| `idempotencyReference` | String | |
| `sendAsset`, `receiveAsset` | Asset | |
| `amount` | CryptoAmount | Asked to sell |
| `outcome` | VenueOrderOutcome | `COMPLETED` or `FAILED` |
| `venueOrderReference` | String? | Binance order ID |
| `sold` | CryptoAmount? | |
| `unfilled` | CryptoAmount? | |
| `proceeds` | CryptoAmount? | |
| `venueFee` | CryptoAmount? | |
| `price` | String? | |
| `failureReason` | String? | |
| `settledAt` | Instant | |
| `tradableRemainder` | CryptoAmount? | Part of `unfilled` a further Venue Order can sell |

### WithdrawCommand

Topic `venue-withdraw-commands`. Producer: exchange-service. Consumer: venue-service (Withdrawal Executor, V4). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | |
| `idempotencyReference` | String, max 64 | Unique in `venue_withdrawal` |
| `asset` | Asset | |
| `amount` | BigDecimal | |
| `address` | String | Recipient Address (payout) or Refund Address (return from the Venue) |

### WithdrawalSettledEvent

Topic `venue-withdrawal-status-notifications`. Producer: venue-service (V4). Consumer: exchange-service (E11). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `withdrawalId` | UUID | `venue_withdrawal.public_id` |
| `exchangeId` | UUID | |
| `idempotencyReference` | String | |
| `amount` | CryptoAmount | |
| `address` | String | |
| `outcome` | WithdrawalOutcome | `COMPLETED` or `FAILED` |
| `venueWithdrawalReference` | String? | |
| `transactionHash` | String? | |
| `fee` | CryptoAmount? | |
| `failureReason` | String? | |
| `settledAt` | Instant | |

## ledger-service events

### PostingRequestedEvent

Topic `ledger-posting-requests`. Producer: exchange-service. Consumer: ledger-service (Posting Consumer, L1). Key: Exchange ID, or Deposit Address.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID? | One of `exchangeId` and `depositAddress` is set |
| `depositAddress` | String? | |
| `reference` | String, max 128 | Unique across `posting` and `posting_refusal` |
| `description` | String, max 255 | |
| `entries` | List of PostingEntry, 2 to 100 | Each: `account` (Account), `side` (`DEBIT` or `CREDIT`), `asset` (Asset), `amount` (positive BigDecimal) |

### PostingProcessedEvent

Topic `ledger-posting-results`. Producer: ledger-service (Ledger Outbox, L4). Consumer: exchange-service (E11). Key: as the request.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID? | |
| `depositAddress` | String? | |
| `reference` | String | Echoes the request |
| `outcome` | PostingOutcome | `POSTED` or `REFUSED` |
| `postingId` | UUID? | `posting.public_id` when posted |
| `refusalReason` | RefusalReason? | `UNBALANCED` or `AMOUNT_EXCEEDS_ASSET_DECIMALS` |

## compliance-service events

### DepositScreeningRequest

Topic `compliance-deposit-screening-requests`. Producer: exchange-service. Consumer: compliance-service (Screening Consumers, O1). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | |
| `reference` | String, max 128 | Unique in `deposit_screening` |
| `asset` | Asset | |
| `depositAddress` | String | |
| `transactionHash` | String | |
| `amount` | BigDecimal | |

### DepositScreeningDecision

Topic `compliance-deposit-screening-results`. Producer: compliance-service (O6). Consumer: exchange-service (E11). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | |
| `reference` | String | Echoes the request |
| `decision` | Decision | `PROCEED`, `HOLD` or `REFUSE` |

### AddressScreeningRequest

Topic `compliance-address-screening-requests`. Producer: exchange-service. Consumer: compliance-service (O1). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | Never null on Kafka; unassigned deposits are screened over HTTP |
| `reference` | String, max 128 | |
| `asset` | Asset | |
| `address` | String | The Refund Address to screen again |

### AddressScreeningDecision

Topic `compliance-address-screening-results`. Producer: compliance-service (O6). Consumer: exchange-service (E11). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | |
| `reference` | String | |
| `decision` | Decision | `PROCEED`, `HOLD` or `REFUSE` |

## exchange-service events

### ExchangeStatusChangedEvent

Topic `exchange-exchange-status-notifications`. Producer: exchange-service (Exchange Outbox, E12). Consumer: exchange-service itself, consumer group `exchange-service-notifier` (Notifier, E13). Key: Exchange ID.

| Field | Type | Note |
|---|---|---|
| `exchangeId` | UUID | |
| `status` | ExchangeStatus | The Status the Guest sees, overlays included (`Exchange.status()`, see [stage-status.md](Information-Stage-Status)). It is also sent when only an overlay changes. |
| `changedAt` | Instant | |

### Outbox entries that are not Kafka events

exchange-service's outbox also carries entries that never reach Kafka. `ExchangeOutboxHandler` runs them after commit: `ExchangeWorkflowStart` starts the Exchange Workflow. `RefundAddressSignalEntry`, `ApprovalSignalEntry`, `ReviewSignalEntry`, `RecoverySignalEntry`, `ExtraDepositSignalEntry` and `ShortfallSignalEntry` signal a Workflow. `WriteOffDueEntry` records a pending Write-off. They share the Exchange's key, so they keep their order with its Kafka events.

## Idempotency references

Every request event carries a reference that the receiver stores under a unique key, so a redelivery finds its first row instead of doing the work twice. exchange-service builds every reference; the other services only store and echo it. The base for an Exchange is `{exchangeId}:{STAGE}`, the Exchange ID followed by the name of the Stage that sent the request. A trailing number has a different meaning by case.

| Request | Format | Trailing `N` | Source |
|---|---|---|---|
| Deposit, sweep, refund and surplus Postings | `{exchangeId}:{STAGE}` then `:{N}` from the second try | Retry after a refused Posting: `N` = refusals so far + 1 | `Exchange.attemptReference` |
| Payout, holding and Venue return Postings | `{exchangeId}:PAYOUT_POSTING_TRIGGERED`, `{exchangeId}:HOLDING_POSTING_TRIGGERED`, `{exchangeId}:VENUE_RETURN_POSTING_TRIGGERED` | none: these Stages have no retry transition, so the reference is never numbered | `Exchange.referenceOf(Stage)` |
| Venue Order and its Posting, sell-back | `{exchangeId}:VENUE_ORDER_TRIGGERED:{n}`, `{exchangeId}:VENUE_ORDER_POSTING_TRIGGERED:{n}` | Venue Order number `n`; a refused Posting adds `:{N}` | `Exchange.referenceOf(Stage, int)` |
| Sweep, refund, holding move transfers; payout and return withdrawals | `{exchangeId}:{STAGE}` then `:{N}` | Transfer attempt after a failed send | `Exchange` lines on `SweepTransfer`, `RefundTransfer`, `HoldingMove`, `PayoutTransfer`, `VenueReturnTransfer` |
| Deposit screening, Venue credit watch | `{exchangeId}:DEPOSIT_SCREENING_TRIGGERED`, `{exchangeId}:VENUE_CREDIT_TRIGGERED` | none | `Exchange.referenceOf(Stage)` |
| Refund Address screening before a refund | `{exchangeId}:REFUND_SCREENING_TRIGGERED:{N}` | Screening number | `Exchange.referenceOf(Stage, int)` |
| Extra deposit, any request | `{exchangeId}:X{hash10}:{STEP}:{N}` | Times that `ExtraDeposit.Step` was entered | `ExtraDeposit.referenceOf`; `hash10` = first 10 hex of SHA-256 of the BitGo transfer ID; `STEP` is `DEPOSIT`, `RETURN`, `RETURNED`, `DROPPED`, `FEE`, `SCREENING`, `HOLD`, `HELD`, `CLAIM`, `CLAIMED` or `ADDRESS` |
| Unassigned deposit | `{depositKey}:DEPOSIT_POSTING_TRIGGERED`, `{depositKey}:RETURN_TRIGGERED:{a}`, `{depositKey}:RETURN_POSTING_TRIGGERED:{a}`, `{depositKey}:RETURN_FEE_POSTING_TRIGGERED:{a}`, `{depositKey}:DEPOSIT_DROPPED` | `a` = return attempt; a Posting retry adds `:{N}` | `UnassignedDeposit`; `depositKey` = first 40 hex of SHA-256 of the length-prefixed transfer ID and address |
| Write-off | `{writeOffId}:WRITE_OFF_POSTING_TRIGGERED` then `:{N}` | Operator's Posting retry | `WriteOff`, ADR-0031 |
| HTTP address screenings (not Kafka) | `{exchangeId}:RECIPIENT_ADDRESS`, `{exchangeId}:REFUND_ADDRESS:CREATION`, `{exchangeId}:REFUND_ADDRESS:{G\|O\|R}{hash16}`, `{exchangeId}:RETURN_DESTINATION:X{hash16}`, `{unassignedDepositId}:RETURN_DESTINATION:U{hash16}` | none | `ScreeningReferences` |

Write-off `origin` values, which make a repeated loss record one Write-off, follow the same style: `{exchangeId}:VENUE_RETURN_SHORTFALL` (then `:{n}`), `{exchangeId}:X{hash10}:DROPPED`, `{depositKey}:DROPPED`.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
