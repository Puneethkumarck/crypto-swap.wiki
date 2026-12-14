# UC-21 Post to the Ledger

**Goal:** record one movement of funds as a balanced Posting in the Ledger, exactly once, before the Exchange moves on.

| | |
|---|---|
| Primary actor | Exchange Workflow (system) |
| Secondary actors | ledger-service, Operator (on a stop) |
| Trigger | A money movement has happened: a deposit confirmed, a sweep credited, a Venue Order filled, a payout or refund sent, a move to the holding wallet |
| Preconditions | The Exchange record holds the amounts to post. The movement's own result has been applied. |
| Specs | [ledger-postings](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/ledger-postings/spec.md), [ledger-service](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/ledger-service/spec.md) |
| ADRs | [ADR-0014](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0014-kafka-for-asynchronous-communication.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0005](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0005-temporal-drives-exchange-lifecycle.md) |

This is the cross-cutting pattern. Every other use case that moves money (UC-04, UC-07, UC-08, UC-09, refunds and returns) draws its Posting as one or two arrows and points here.

## Sequence

```mermaid
sequenceDiagram
  autonumber
  actor OPR as Operator
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant OUT as Exchange Outbox
  participant RC as Result Consumers
  participant OPS as Ops Console API
  participant PC as Posting Consumer
  participant LED as Ledger
  participant LOUT as Ledger Outbox

  WF->>ACT: requestPosting exchangeId [Temporal Activity]
  ACT->>ACT: Stage to X_POSTING_TRIGGERED, entries from the Exchange record
  ACT->>OUT: PostingRequestedEvent reference exchangeId:X_POSTING_TRIGGERED [outbox row, same MySQL transaction]
  ACT-->>WF: ResultWait reference and timeout
  OUT-->>PC: PostingRequestedEvent key exchangeId [Kafka ledger-posting-requests]
  PC->>LED: handle PostingRequest
  alt reference already handled
    Note over PC,LED: Same fingerprint: redelivery ignored, nothing published.<br/>Other fingerprint: ReferenceReusedException, retries, then the DLT.
  else balanced per Asset and within Asset decimals
    LED->>LOUT: save Posting, PostingProcessedEvent POSTED [same MySQL transaction]
  else unbalanced or too many decimals
    LED->>LOUT: save PostingRefusal, PostingProcessedEvent REFUSED with reason
  end
  LOUT-->>RC: PostingProcessedEvent key exchangeId [Kafka ledger-posting-results]
  RC-->>WF: signal depositPosted reference and outcome [Temporal]
  alt POSTED before the timeout
    WF->>ACT: applyPosting reference POSTED [Temporal Activity]
    ACT->>ACT: Stage to X_POSTING_COMPLETED
  else REFUSED
    WF->>ACT: applyPosting reference REFUSED
    ACT->>ACT: Stage to X_POSTING_FAILED, reference kept as refused
  else no result within EXCHANGE_POSTING_TIMEOUT, 30 min
    WF->>ACT: postingTimedOut [Temporal Activity]
    ACT->>ACT: Stage to X_POSTING_FAILED, Guest read shows delayed
  end
  opt stopped in X_POSTING_FAILED
    OPR->>OPS: POST /ops/v1/exchanges/:exchangeId/recovery RETRY [HTTP]
    OPS->>OUT: RecoveryOrdered entry [outbox row]
    OUT-->>WF: signal recoveryOrdered [Temporal]
    WF->>ACT: carryOut [Temporal Activity]
    ACT->>OUT: PostingRequestedEvent, same reference after a timeout, reference with :2 after a refusal
  end
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: a Temporal Activity, an in-process call or an HTTP request |
| `-->>` | Reply, or an asynchronous message: a Kafka event or a Temporal signal |
| `[Kafka topic]` | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). ledger-service topics may carry a `RESOURCE_NAME_PREFIX`. |
| `X_POSTING_*` | Stands for the Stage family of the movement, such as `DEPOSIT_POSTING_*` or `SWEEP_POSTING_*` |
| `:exchangeId` | A path or reference placeholder. Mermaid text cannot hold braces, so `{exchangeId}` is written `:exchangeId`. |
| Note | Behaviour inside one participant that has no message of its own |

## Narrative

An Activity of the Exchange Workflow writes the new Stage and a `PostingRequestedEvent` in one MySQL transaction (ADR-0024). The reference is the Exchange ID and the Stage, such as `exchangeId:DEPOSIT_POSTING_TRIGGERED`. The Exchange Outbox publishes it after commit. ledger-service's Posting Consumer hands it to the Ledger. The Ledger looks the reference up first. A new, balanced request becomes a Posting; an unbalanced one, or one with more decimals than its Asset has, becomes a recorded refusal. Either way one `PostingProcessedEvent` goes out through the Ledger Outbox. exchange-service's Result Consumers turn it into a `depositPosted` signal: that signal carries every Posting result of the Exchange Workflow, not only the deposit's. The Workflow applies the result for the reference it waits on and ignores any other.

## Posting kinds

| Movement | Stage family | Entries (debit then credit) |
|---|---|---|
| Deposit confirmed | `DEPOSIT_POSTING_*` | `CUSTODY` / `OWED_TO_GUESTS` |
| Sweep credited at the Venue | `SWEEP_POSTING_*` | `VENUE` / `CUSTODY`; network fee `NETWORK_FEES` / `CUSTODY` |
| Venue Order filled | `VENUE_ORDER_POSTING_*` (numbered) | sold `OWED_TO_GUESTS` / `VENUE`; proceeds `VENUE` / `OWED_TO_GUESTS`; fee `VENUE_FEES` / `VENUE`; leftover `OWED_TO_GUESTS` / `MARGIN` |
| Payout confirmed | `PAYOUT_POSTING_*` | paid `OWED_TO_GUESTS` / `VENUE`; network fee `NETWORK_FEES` / `VENUE` and `OWED_TO_GUESTS` / `NETWORK_FEES`; Venue fees `OWED_TO_GUESTS` / `VENUE_FEES`; Margin `OWED_TO_GUESTS` / `MARGIN` |
| Refund confirmed | `REFUND_POSTING_*` | `OWED_TO_GUESTS` debited, `CUSTODY` or `HOLDING_WALLET` credited; any fee withheld or paid goes through `NETWORK_FEES` |
| Move to the holding wallet | `HOLDING_POSTING_*` | moved `HOLDING_WALLET` / `CUSTODY`; withheld `OWED_TO_GUESTS` / `NETWORK_FEES`; fee `NETWORK_FEES` / `CUSTODY` |
| Return from the Venue, sell-back, surplus | `VENUE_RETURN_POSTING_*`, `VENUE_SELL_BACK_POSTING_*`, `VENUE_RETURN_SURPLUS_POSTING_*` | As built in `ExchangeEventMapper` |

## Alternate and error flows

- **Redelivered request.** The Ledger finds the reference and publishes nothing new. The Workflow already has, or will get, the first result.
- **Reference reused for other entries.** `ReferenceReusedException` is retried a bounded number of times, then the record goes to the dead-letter topic, which raises an alert.
- **Refused Posting.** The Exchange stops in its `_FAILED` Stage with the reference kept. An operator's retry asks under a new numbered reference, such as `exchangeId:DEPOSIT_POSTING_TRIGGERED:2`, built again from the Exchange.
- **Timeout.** The Exchange stops for an operator (UC-18). The retry repeats the same reference, because the first request may have landed. A result that arrives after the timeout is still applied.
- **Postings that do not stop the Exchange.** Once coins have left, a Posting problem no longer blocks the Guest's outcome. A refused payout Posting moves the Exchange to `PAYOUT_POSTING_FAILED` (still Finished) for an operator to record, and the Workflow goes on to the cooldown; a timed-out one is marked failed and the Workflow waits on for the late result. The refund, holding and Venue return Postings are applied later in a side branch of the Workflow when they time out, so the cooldown starts without them.
- **Extra deposit Postings.** `DepositPostedHandler` first offers each result to the extra deposits; a result for an extra deposit's reference goes to its `ExtraDepositWorkflow`, not to the Exchange Workflow.
- **No Exchange.** An unassigned deposit's Posting and a Write-off's Posting are keyed by the Deposit Address or the Write-off key, and their results go to their own handlers, not to an Exchange Workflow.

## Postconditions

- One Posting, or one recorded refusal, exists per reference in ledger-service.
- The Exchange is in `X_POSTING_COMPLETED`, or stopped in `X_POSTING_FAILED` for an operator.
- Balances per account and Asset can be read on `GET /internal/v1/balances`, and an Exchange's Postings on `GET /internal/v1/exchanges/:exchangeId/postings`.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`post`, `postSweep`, `postVenueOrder`, `postPayout`, `refundSent`, `untilApplied`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/PostingActivitiesImpl.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/stream/OutboxEventPublisher.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/stream/mapper/ExchangeEventMapper.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/stream/PostingResultConsumer.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/DepositPostedHandler.java`
- `ledger-service/ledger-service/src/main/java/com/cryptoswap/ledger/application/stream/posting/PostingRequestedConsumer.java`
- `ledger-service/ledger-service/src/main/java/com/cryptoswap/ledger/domain/posting/PostingCommandHandler.java`
- `ledger-service/ledger-service-api/src/main/java/com/cryptoswap/ledger/api/model/PostingRequestedEvent.java`

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
