# UC-11 Expire and release the Deposit Address

| | |
|---|---|
| Goal | Expire an Exchange that got no deposit, still accept a late deposit for a while, and give the Deposit Address back to the pool once no deposit can still need it. |
| Primary actor | Exchange Workflow (durable timers). No persona acts. |
| Trigger | The deposit deadline passes (`EXCHANGE_DEPOSIT_WINDOW`, 24 hours), or the Exchange is finished with its address: Finished, Refunded, or moved to the holding wallet. |
| Preconditions | The Exchange holds a Deposit Address reserved at creation (UC-02). Its Workflow runs with the Exchange ID as its Workflow ID. |
| Specs | [exchange-workflow](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-workflow/spec.md), [exchange-deposit](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-deposit/spec.md), [deposit-address-cooldown](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-address-cooldown/spec.md), [deposit-address-pool](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/deposit-address-pool/spec.md), [exchange-status-notifications](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-status-notifications/spec.md) |
| ADRs | [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md), [ADR-0020](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0020-pool-slot-is-not-an-aggregate-yet.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0029](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0029-the-deposit-address-release-asks-for-no-result.md) |

## 11.1 Expiry, late-deposit window and release

![UC-11: expiry, the late-deposit window and the release of the Deposit Address, as 17 numbered steps](img/uc11_expire_and_release_the_deposit_address.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it: a durable Workflow timer or a Workflow state (ADR-0024) |
| Kafka topic in a step | Event written through the sender's outbox |

| Step | Detail |
|---|---|
| 1 | Temporal Activity |
| 2 | Stage `EXPIRED`, only if still `AWAITING_DEPOSIT` |
| 3 | `ExchangeStatusChangedEvent` Expired, in the same transaction |
| 4 | The relay sends the committed entry to Kafka `exchange-exchange-status-notifications` |
| 5 | The late-deposit window ends at the deadline plus `EXCHANGE_LATE_DEPOSIT_WINDOW` |
| 6 | Kafka `custody.deposit-notifications.v1` |
| 7 | Temporal signal |
| 8 | Temporal Activity; Status Confirming |
| 9 | Temporal Activity |
| 10 | Close time is now plus `EXCHANGE_DEPOSIT_ADDRESS_COOLDOWN` |
| 12 | Temporal Activity |
| 13 | `releasedAt` is the time the release was requested |
| 14 | `ReleaseDepositAddressCommand` keyed by Exchange ID, in the same transaction |
| 15 | Kafka `custody.deposit-address-releases.v1` |
| 16 | The slot is freed only if it still names this Exchange; nothing is published |
| 17 | The address is held for the transfer |

**Narrative.** The Workflow owns three timers: the 24-hour deposit deadline, the 7-day late-deposit window and the 7-day cooldown. When the deadline passes with no deposit, an Activity moves the Exchange to Expired and publishes the Status change in the same transaction. A first deposit inside the late-deposit window is taken as any deposit. When the window closes with nothing recorded, the cooldown starts. The same cooldown starts after a Finished payout's Posting result, after a refund's Posting result, and after a holding move's Posting result (UC-10). When the cooldown closes, one Activity records `releasedAt` and publishes `ReleaseDepositAddressCommand` in one transaction. No Stage changes and no result is awaited. custody-service frees the slot once and never frees one assigned to another Exchange since.

## Alternate and error flows

- **Deposit seen before the deadline but not confirmed.** The Exchange is not expired; the Workflow waits for confirmations (UC-04).
- **Late deposit in another Asset.** The Exchange stays Expired and the deposit opens an extra deposit (UC-13).
- **Drop of a deposit.** A drop returns the Exchange to Waiting. The deadline and the late-deposit window apply again from the original deadline.
- **Another transfer keeps the address.** A report in the Exchange's own Asset that the Workflow reads between the window's close and the cooldown's start holds the address for an operator. No release is requested.
- **An extra deposit keeps the address.** The address is held for the open record. That record's Extra Deposit Workflow releases it once the last record closes (UC-13).
- **A settled cooldown deposit moves the close time later.** The Exchange's Workflow, reaching the old time, records nothing and completes. The deposit's Workflow releases at the new time (UC-14).
- **custody-service cannot apply the release.** Its consumer retries a bounded number of times, then dead-letters for an operator. The Exchange stays recorded as released. No funds are at stake.

## Postconditions

- The Exchange is Expired with no deposit, or has gone on with its late deposit.
- After the cooldown, `releasedAt` is recorded and the slot is free for the next Exchange of its Asset.
- The Exchange Workflow has completed, unless a later step still waits.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`runSteps`, `coolDown`, `keepOrRelease`)
- `.../infrastructure/workflow/CooldownActivitiesImpl.java`, `DepositActivitiesImpl.java`
- `.../infrastructure/stream/ExchangeOutboxHandler.java`
- `exchange-service/exchange-service/src/main/resources/application.yml` (`ReleaseDepositAddressCommand` to `custody.deposit-address-releases.v1`)
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/application/stream/ReleaseDepositAddressConsumer.java`, `ReleaseDepositAddressDeadLetterConsumer.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/depositaddress/`
- Business tests: `ExchangeExpiryBusinessTest`, `DepositAddressCooldownBusinessTest`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
