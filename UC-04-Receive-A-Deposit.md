# UC-04 Receive a deposit

**Goal:** see the Guest's deposit at the Deposit Address, follow it to its required confirmations and record it, acting only on what BitGo's API says.

| | |
|---|---|
| Primary actor | Guest (sends the coins) |
| Secondary actors | BitGo (custody vendor), blockchain network |
| Trigger | BitGo calls the transfer webhook for a wallet; the webhook is only a hint |
| Preconditions | The Exchange waits in `AWAITING_DEPOSIT` with its Workflow running (UC-02). The transfer webhooks are registered (diagram 3). |
| Specs | [deposit-notification](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-notification/spec.md), [exchange-deposit](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-deposit/spec.md), [deposit-drop](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-drop/spec.md), [transfer-webhook-registration](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/transfer-webhook-registration/spec.md), [custody-service](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/custody-service/spec.md) |
| ADRs | [ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md), [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md), [ADR-0012](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0012-guest-and-webhook-access.md), [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md) |

## Sequence 1: deposit seen, confirmed and posted

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant BG as BitGo
  participant WR as BitGo Webhook Receiver
  participant DT as Deposit Tracker
  participant COUT as Custody Outbox
  participant RC as Result Consumers
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities

  G->>BG: send coins to the Deposit Address [blockchain network]
  loop at first sight, then at the required confirmations
    BG->>WR: POST /webhooks/bitgo/transfers with X-Signature-SHA256 [HTTPS via the ingress]
    WR->>DT: receive body of at most 64 KiB and the signature
    DT->>DT: verify the signature, read the notice as a hint only
    DT->>BG: GET /api/v2/:coin/wallet/:walletId/transfer/:transferId [HTTPS]
    BG-->>DT: transfer state, confirmations, credits per address
    alt a receive into a deposit wallet, new or with more confirmations
      DT->>COUT: Deposit saved, DepositNotification exchangeId, transferId, amount, confirmations [same MySQL transaction]
    else a replay with nothing new, or a receive into a holding wallet
      Note over DT: nothing published
    end
    WR-->>BG: 200
    COUT-->>RC: DepositNotification key exchangeId [Kafka custody.deposit-notifications.v1]
    RC-->>WF: signal depositSeen transferId and confirmations [Temporal]
    WF->>ACT: recordDeposit [Temporal Activity]
    ACT->>ACT: Stage to DEPOSIT_CONFIRMING, or DEPOSIT_CONFIRMED once the confirmations are reached
    Note over ACT: Each Status change goes out as ExchangeStatusChangedEvent<br/>on exchange-exchange-status-notifications, read by the Notifier.
  end
  WF->>WF: deposit confirmed, later reports go to a side branch as extra deposits
  WF->>ACT: requestPosting, deposit Posting CUSTODY to OWED_TO_GUESTS as in UC-21
  Note over WF,ACT: Once posted, the Workflow asks for screening (UC-05).
  opt no deposit by the deposit deadline, 24 h
    WF->>ACT: expire [Temporal Activity, durable timer]
    ACT->>ACT: Stage EXPIRED, late-deposit deadline is 7 days on
    alt a first deposit inside the late-deposit window
      Note over WF: back to DEPOSIT_CONFIRMING and on as above
    else nothing by the late-deposit deadline
      WF->>ACT: startCooldown, then releaseAddress after 7 days
      Note over ACT: ReleaseDepositAddressCommand to custody-service<br/>[Kafka custody.deposit-address-releases.v1], no result awaited (ADR-0029)
    end
  end
```

## Sequence 2: deposit dropped from the chain

```mermaid
sequenceDiagram
  autonumber
  participant BG as BitGo
  participant WR as BitGo Webhook Receiver
  participant DT as Deposit Tracker
  participant COUT as Custody Outbox
  participant RC as Result Consumers
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities

  BG->>WR: POST /webhooks/bitgo/transfers [HTTPS]
  WR->>DT: receive
  DT->>BG: GET /api/v2/:coin/wallet/:walletId/transfer/:transferId [HTTPS]
  BG-->>DT: transfer the vendor now reports dropped
  DT->>COUT: Deposit marked dropped, DepositDroppedNotification [same MySQL transaction]
  COUT-->>RC: DepositDroppedNotification key exchangeId [Kafka custody.deposit-dropped-notifications.v1]
  RC-->>WF: signal depositDropped transferId [Temporal]
  alt the dropped deposit was recorded and not yet confirmed
    WF->>ACT: dropDeposit [Temporal Activity]
    ACT->>ACT: Stage back to AWAITING_DEPOSIT, Status Waiting
    WF->>WF: original deadline applies again, other transfers seen are applied again in order
  else already confirmed
    WF->>ACT: dropDeposit
    ACT->>ACT: nothing changes, logged at ERROR for an operator
  end
```

## Sequence 3: transfer webhooks kept registered

```mermaid
sequenceDiagram
  autonumber
  participant JOB as Custody Jobs
  participant BG as BitGo

  loop TransferWebhookReconciliationJob every 10 min, one replica at a time
    JOB->>BG: GET /api/v2/:coin/wallet/:walletId/webhooks per deposit and holding wallet [HTTPS]
    BG-->>JOB: webhooks with their confirmations and condition
    opt a needed threshold has no usable webhook, 0 or the Asset's required confirmations
      JOB->>BG: POST /api/v2/:coin/wallet/:walletId/webhooks [HTTPS]
    end
    opt a suspended webhook of ours whose replacement is in place
      JOB->>BG: DELETE /api/v2/:coin/wallet/:walletId/webhooks [HTTPS]
    end
  end
  Note over JOB: A failed run sets the gauge transfer.webhooks.reconciliation.failed to 1 and logs at ERROR.
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: HTTP request, in-process call or Temporal Activity |
| `-->>` | Reply, or an asynchronous message: a Kafka event or a Temporal signal |
| `[Kafka topic]` | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014) |
| `:coin`, `:walletId`, `:transferId` | Path placeholders; Mermaid text cannot hold braces |
| Self-call on the Workflow | Workflow logic with no Activity, such as a timer or a branch |

## Narrative

BitGo calls `/webhooks/bitgo/transfers`, the one vendor route the ingress forwards (ADR-0012). The Deposit Tracker checks the signature and treats the body as a hint only: it fetches the transfer from BitGo and acts on that answer (ADR-0004), so a forged or replayed webhook records nothing. Each credit to one of our addresses becomes a deposit record, published when first seen and again as it gains confirmations, once per change. The webhooks fire at first sight and at each Asset's required confirmations, which the reconciliation job keeps registered. exchange-service's Result Consumers turn each `DepositNotification` into a `depositSeen` signal, and an Activity moves the Exchange to Confirming, then to `DEPOSIT_CONFIRMED`. The Workflow then asks the Ledger to record the deposit as owed to the Guest (UC-21), and screening follows (UC-05). The 24-hour expiry and the 7-day late-deposit window are durable Workflow timers (ADR-0005).

## Alternate and error flows

- **Bad signature or oversized body.** The webhook is refused and nothing is fetched or published.
- **Replay or concurrent delivery.** The same vendor event changes state once; exactly one notification is published.
- **Outgoing transfer.** A webhook for a send out of our wallet goes to the Transfer Executor's confirmation, not to the Deposit Tracker (UC-07).
- **Receive into a holding wallet.** Never a deposit; logged only.
- **No Exchange holds the address.** The notification carries no Exchange ID, is keyed by the Deposit Address, and becomes an Unassigned deposit owed to its unknown sender (UC-15).
- **Redelivered notification.** The Workflow skips a report no newer than the one it applied.
- **Second transfer or another Asset.** After the first deposit is confirmed, a later report is recorded as an extra deposit with its own Workflow (UC-13), and keeps the Deposit Address from release. `DepositNotifiedHandler` records a later deposit directly when it does not need the Workflow.
- **Late deposit.** A first deposit inside the 7-day window takes an Expired Exchange back to Confirming; its fresh Estimate is compared with the original before the sweep (UC-06). Expiry and the address release are drawn in full in UC-11.
- **Posting refused or timed out.** The Exchange stops in `DEPOSIT_POSTING_FAILED` for an operator, and is not screened (UC-21).
- **Reconciliation call fails.** That wallet is skipped, the others are still reconciled, and the run is marked failed.

## Postconditions

- The Exchange is in `DEPOSIT_POSTING_COMPLETED` (Status Confirming) with the confirmed deposit recorded, and the Ledger owes the amount to the Guest.
- Or the Exchange is Expired, with its Deposit Address released after the cooldown.

## Observed in

- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/application/controller/webhook/BitGoWebhookController.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/webhook/TransferNoticeService.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/deposit/DepositCommandHandler.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/webhook/TransferWebhookService.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/application/job/TransferWebhookReconciliationJob.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/infrastructure/client/bitgo/BitGoFeignClient.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/stream/DepositNotificationConsumer.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/DepositNotifiedHandler.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`runSteps`, `applyDrop`, `coolDown`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/DepositActivitiesImpl.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java` (`recordDeposit`, `dropDeposit`, `expire`)
- Business tests: `ExchangeDepositBusinessTest`, `ExchangeDepositDropBusinessTest`, `ExchangeExpiryBusinessTest` (`shouldReturnAnExpiredExchangeToConfirmingOnALateDeposit`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
