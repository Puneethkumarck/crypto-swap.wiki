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

![UC-04 sequence 1: a deposit is seen, confirmed and posted, as 17 numbered steps](img/uc04_receive_a_deposit_1.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Dashed bar from an outbox or the Result Consumers | An asynchronous message: a Kafka event, written through the publisher's transactional outbox and keyed by the Exchange ID (ADR-0014), or a Temporal signal |
| Pill in the Exchange Workflow lane | Workflow logic with no Activity, such as a timer or a branch |

| Step | Detail |
|---|---|
| 1 | On the blockchain network |
| 2 | `POST /webhooks/bitgo/transfers` with `X-Signature-SHA256`, over HTTPS via the ingress |
| 3 | A body of at most 64 KiB, and the signature |
| 4 | The notice is read as a hint only |
| 5 | `GET /api/v2/:coin/wallet/:walletId/transfer/:transferId` over HTTPS |
| 6 | Transfer state, confirmations, credits per address |
| 7 | A receive into a deposit wallet, new or with more confirmations: the Deposit and a `DepositNotification` with exchangeId, transferId, amount and confirmations, in the same MySQL transaction |
| 9 | Kafka `custody.deposit-notifications.v1`, key exchangeId |
| 10 | Temporal signal `depositSeen` with transferId and confirmations |
| 11, 14, 15, 17 | Temporal Activities; `expire` runs on a durable timer |
| 12 | Stage `DEPOSIT_CONFIRMING`, or `DEPOSIT_CONFIRMED` once the confirmations are reached. Each Status change goes out as `ExchangeStatusChangedEvent` on `exchange-exchange-status-notifications`, read by the Notifier |
| 13 | Deposit confirmed; later reports go to a side branch as extra deposits |
| 14 | Deposit Posting `CUSTODY` to `OWED_TO_GUESTS`, as in UC-21 |
| 16 | Stage `EXPIRED`; the late-deposit deadline is 7 days on |
| 17 | `startCooldown`, then `releaseAddress` after 7 days: `ReleaseDepositAddressCommand` on Kafka `custody.deposit-address-releases.v1` |

## Sequence 2: deposit dropped from the chain

![UC-04 sequence 2: a deposit dropped from the chain, as 12 numbered steps](img/uc04_receive_a_deposit_2.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Dashed bar from an outbox or the Result Consumers | An asynchronous message: a Kafka event, written through the publisher's transactional outbox and keyed by the Exchange ID (ADR-0014), or a Temporal signal |
| Pill in the Exchange Workflow lane | Workflow logic with no Activity, such as a timer or a branch |

| Step | Detail |
|---|---|
| 1 | `POST /webhooks/bitgo/transfers` over HTTPS |
| 3 | `GET /api/v2/:coin/wallet/:walletId/transfer/:transferId` over HTTPS |
| 4 | The transfer the vendor now reports dropped |
| 5 | Deposit marked dropped and a `DepositDroppedNotification` written, in the same MySQL transaction |
| 6 | Kafka `custody.deposit-dropped-notifications.v1`, key exchangeId |
| 7 | Temporal signal `depositDropped` with transferId |
| 8, 11 | `dropDeposit`, a Temporal Activity |
| 9 | Stage back to `AWAITING_DEPOSIT`, Status Waiting |
| 10 | The original deadline applies again; other transfers seen are applied again in order |
| 12 | Nothing changes; logged at ERROR for an operator |

## Sequence 3: transfer webhooks kept registered

![UC-04 sequence 3: the transfer webhooks are kept registered, as 4 numbered steps](img/uc04_receive_a_deposit_3.svg)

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
| 1–4 | `TransferWebhookReconciliationJob`, over HTTPS to `/api/v2/:coin/wallet/:walletId/webhooks` |
| 1 | `GET` per deposit and holding wallet |
| 3 | `POST` when a needed threshold, 0 or the Asset's required confirmations, has no usable webhook |
| 4 | `DELETE` a suspended webhook of ours whose replacement is in place |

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
