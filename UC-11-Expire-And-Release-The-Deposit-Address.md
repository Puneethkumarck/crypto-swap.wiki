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

```mermaid
sequenceDiagram
  autonumber
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant AGG as Exchange Aggregate
  participant OBX as Exchange Outbox
  participant RC as Result Consumers
  participant TRK as Deposit Tracker
  participant POOL as Deposit Address Pool

  Note over WF: started through the outbox at creation, expiry timer armed at the deposit deadline
  WF->>ACT: expiry timer fired, expire [Temporal Activity]
  ACT->>AGG: Stage EXPIRED, if still AWAITING_DEPOSIT
  ACT->>OBX: ExchangeStatusChangedEvent Expired, same transaction
  OBX->>OBX: send [Kafka exchange-exchange-status-notifications]
  ACT-->>WF: late-deposit window ends at deadline plus EXCHANGE_LATE_DEPOSIT_WINDOW
  alt deposit inside the late-deposit window
    TRK->>RC: DepositNotification [Kafka custody.deposit-notifications.v1]
    RC->>WF: depositSeen [Temporal signal]
    WF->>ACT: record deposit, Status Confirming [Temporal Activity]
    Note over WF: goes on as any deposit (UC-04), the address is released after the Exchange settles
  else window closes with no deposit
    WF->>ACT: start the cooldown [Temporal Activity]
    ACT->>AGG: record cooldown close time, now plus EXCHANGE_DEPOSIT_ADDRESS_COOLDOWN
    ACT-->>WF: close time
    Note over WF: durable timer until the cooldown closes, 7 days by default
    WF->>ACT: release the address [Temporal Activity]
    alt no other transfer or extra deposit keeps the address
      ACT->>AGG: record releasedAt, the time the release was requested
      ACT->>OBX: ReleaseDepositAddressCommand keyed by Exchange ID, same transaction
      OBX->>POOL: ReleaseDepositAddressCommand [Kafka custody.deposit-address-releases.v1]
      POOL->>POOL: free the slot if it still names this Exchange, publish nothing
    else another transfer keeps it
      ACT->>AGG: hold the address for the transfer, log at ERROR
    end
    Note over WF: Workflow completes, no result is awaited (ADR-0029)
  end
```

| Element | Meaning |
|---|---|
| `participant` | A component from the [component map](Context-Component-Map) |
| `Note over WF` | A durable Workflow timer or a Workflow state (ADR-0024) |
| `[Kafka topic]` | Event written through the sender's outbox; `OBX->>OBX` is the relay sending a committed entry |
| `[Temporal signal]`, `[Temporal Activity]` | A signal into the Workflow, or an Activity it runs |
| Dashed arrow | The Activity's answer back to the Workflow |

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
