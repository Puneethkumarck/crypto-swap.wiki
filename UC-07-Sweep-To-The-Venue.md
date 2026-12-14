# UC-07 Sweep to the Venue

**Goal:** move the screened deposit from its Deposit Address to the Venue's funding address, once, wait for the Venue to credit it, and record the sweep in the Ledger.

| | |
|---|---|
| Primary actor | Exchange Workflow (system) |
| Secondary actors | BitGo (send), Binance (funding address, credit), Operator (on a stop) |
| Trigger | The amount received is within the limits and has not drifted, or the Guest approved (UC-06) |
| Preconditions | The deposit is confirmed, posted and cleared (UC-04, UC-05). |
| Specs | [exchange-sweep](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-sweep/spec.md), [custody-transfers](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/custody-transfers/spec.md), [venue-funding-address](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-funding-address/spec.md), [venue-deposit-credit](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-deposit-credit/spec.md) |
| ADRs | [ADR-0002](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0002-transfer-deposit-to-venue-per-exchange.md), [ADR-0021](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0021-deposit-watch-counts-only-its-own-failures.md), [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md) |

## Sequence 1: the sweep is requested and sent

```mermaid
sequenceDiagram
  autonumber
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant VAPI as Internal Venue API
  participant OUT as Exchange Outbox
  participant TX as Transfer Executor
  participant COUT as Custody Outbox
  participant WR as BitGo Webhook Receiver
  participant DT as Deposit Tracker
  participant RC as Result Consumers
  participant BG as BitGo
  participant BN as Binance

  WF->>ACT: requestSweep [Temporal Activity, at most 10 attempts]
  ACT->>VAPI: GET /internal/v1/funding-addresses asset [HTTP]
  VAPI->>BN: GET /sapi/v1/capital/deposit/address [HTTPS]
  VAPI-->>ACT: FundingAddressResponse, fresh on every call
  ACT->>OUT: Stage SWEEP_TRIGGERED, Status Exchanging, RequestTransferCommand SWEEP_TO_VENUE reference exchangeId:SWEEP_TRIGGERED [outbox row, same MySQL transaction]
  ACT-->>WF: ResultWait with EXCHANGE_SWEEP_TIMEOUT, 2 h
  OUT-->>TX: RequestTransferCommand key exchangeId [Kafka custody.transfer-requests.v1]
  TX->>TX: record the transfer once per reference, commit a claim claimed_until now plus 30 s
  opt a send was attempted by an earlier delivery
    TX->>BG: GET /api/v2/:coin/wallet/:walletId/transfer/sequenceId/:sequenceId [HTTPS]
    Note over TX,BG: Found: settle from it, no second send.<br/>Not found: send as below.
  end
  TX->>TX: validate the destination, commit send_attempted_at
  TX->>BG: POST /api/v2/:coin/wallet/:walletId/sendcoins, sequenceId is the transfer's public ID [HTTPS]
  alt BitGo accepts
    BG-->>TX: send accepted, transfer recorded ACCEPTED, no result yet
    BG->>WR: POST /webhooks/bitgo/transfers for the send once it confirms on chain [HTTPS]
    WR->>DT: receive, signature checked
    DT->>BG: GET /api/v2/:coin/wallet/:walletId/transfer/:transferId, a send out of our wallet [HTTPS]
    DT->>TX: TransferConfirmationService matches the send by sequenceId
    TX->>COUT: transfer COMPLETED, TransferSettledEvent hash and fee [same MySQL transaction]
  else BitGo refuses or moves no coins
    BG-->>TX: refusal
    TX->>COUT: TransferSettledEvent FAILED with the reason [same MySQL transaction]
  end
  COUT-->>RC: TransferSettledEvent key exchangeId [Kafka custody.transfer-results.v1]
  RC-->>WF: signal transferSettled reference and outcome [Temporal]
  WF->>ACT: applySweep
  ACT->>ACT: Stage SWEEP_COMPLETED, or SWEEP_FAILED for an operator on FAILED
```

## Sequence 2: the Venue credits the sweep and the Ledger records it

```mermaid
sequenceDiagram
  autonumber
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant OUT as Exchange Outbox
  participant DW as Deposit Watch
  participant VOUT as Venue Outbox
  participant RC as Result Consumers
  participant BN as Binance

  WF->>ACT: requestVenueCredit [Temporal Activity]
  ACT->>OUT: Stage VENUE_CREDIT_TRIGGERED, WatchDepositCommand reference exchangeId:VENUE_CREDIT_TRIGGERED, transaction hash, Asset [outbox row]
  ACT-->>WF: ResultWait with EXCHANGE_VENUE_CREDIT_TIMEOUT, 2 h
  OUT-->>DW: WatchDepositCommand key exchangeId [Kafka venue-watch-deposit-commands]
  DW->>DW: start one watch per reference
  loop DepositCreditPollJob every 30 s, a page of open watches
    DW->>BN: GET /sapi/v1/capital/deposit/hisrec by transaction hash [HTTPS]
    BN-->>DW: pending, or credited with the amount
  end
  DW->>VOUT: watch CREDITED, DepositCreditedEvent [same MySQL transaction]
  VOUT-->>RC: DepositCreditedEvent key exchangeId [Kafka venue-deposit-watch-status-notifications]
  RC-->>WF: signal venueCredited reference [Temporal]
  WF->>ACT: applyVenueCredit
  ACT->>ACT: Stage VENUE_CREDIT_COMPLETED
  WF->>ACT: requestSweepPosting, VENUE debit and CUSTODY credit plus the network fee, as in UC-21
  Note over WF,ACT: Posted: SWEEP_POSTING_COMPLETED, and Venue Order 1 is requested (UC-08).
  opt a wait passes its timeout, sweep 2 h, credit 2 h or Posting 30 min
    WF->>ACT: sweepTimedOut, venueCreditTimedOut or sweepPostingTimedOut
    ACT->>ACT: Stage SWEEP_FAILED, VENUE_CREDIT_FAILED or SWEEP_POSTING_FAILED, delayed
    Note over WF: Waits with no timeout for the late result or an operator's recoveryOrdered signal.
  end
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: Temporal Activity, HTTP request or in-process call |
| `-->>` | Reply, or an asynchronous message: a Kafka event or a Temporal signal |
| `[Kafka topic]` | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). venue-service topics may carry a `RESOURCE_NAME_PREFIX`. |
| `[outbox row]` | Written in the same MySQL transaction as the Stage change (ADR-0024) |
| Claim | `claimed_until`, committed before the vendor call so a second delivery sends nothing (ADR-0022) |
| `:coin`, `:walletId`, `:transferId`, `:sequenceId` | Path placeholders; Mermaid text cannot hold braces |

## Narrative

The Activity that requests the sweep first reads the Venue's funding address for the send Asset. This is a fresh synchronous read, because a stale address would lose the sweep (ADR-0024). It then writes `SWEEP_TRIGGERED` and a `RequestTransferCommand` in one transaction; the Status becomes Exchanging. In custody-service the Transfer Executor records the transfer under its reference and commits a claim before it calls BitGo (ADR-0022). It also commits `send_attempted_at` before the send, and sends with the transfer's public ID as BitGo's `sequenceId`, so a redelivery after a crash looks the send up instead of sending twice. An accepted send is not yet a result: custody-service reports it completed only when the BitGo webhook for the send shows it confirmed on chain. That result reaches the Workflow as a `transferSettled` signal. The Workflow then asks venue-service to watch for the Venue's credit of the transaction. The Deposit Watch's poll job checks Binance's deposit history until the credit shows. Only after the credit is the sweep posted to the Ledger, moving the coins from `CUSTODY` to `VENUE`.

## Alternate and error flows

- **Funding address unreadable.** Failures are retried up to 10 times; a refusal or an unusable answer is not retried. The Exchange then stops in `SWEEP_FAILED` with no transfer requested.
- **Redelivered request.** The reference finds the recorded transfer. A live claim makes the second delivery throw a retryable `TransferRaceException` and send nothing.
- **Send outcome unknown.** The transfer stays in flight. Bounded retries end in the dead-letter topic for an operator, never in a guessed result.
- **Send awaiting BitGo approval.** Left in flight and not sent again.
- **Failed on chain or refused.** `TransferSettledEvent` FAILED; the Exchange stops in `SWEEP_FAILED`. An operator can retry, which asks under a new numbered reference, or choose a refund from custody.
- **Accepted but not confirming.** `TransferConfirmationOverdueJob` logs it at ERROR once, past the confirmation deadline (2 h by default).
- **Credit never shows.** A watch whose checks fail for its own reasons is parked after 5 failed checks (ADR-0021); a Venue outage counts nothing. The Exchange times out to `VENUE_CREDIT_FAILED`, and a late credit is still applied.
- **Results redelivered.** Each result is applied once for the reference awaited; business tests check that the credit and the Posting are asked for once.

## Postconditions

- The coins are at the Venue, the Exchange is in `SWEEP_POSTING_COMPLETED` (Exchanging), and the Ledger holds the sweep. Conversion follows (UC-08).
- Or the Exchange is stopped in a `_FAILED` Stage, shown as delayed, for an operator (UC-18).

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`checkAndSweep`, `settleSweep`, `awaitVenueCredit`, `postSweep`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/SweepActivitiesImpl.java`, `VenueCreditActivitiesImpl.java`, `SweepPostingActivitiesImpl.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/SweepRequester.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java` (`requestSweep`, `applySweep`, `requestVenueCredit`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/stream/TransferResultConsumer.java`, `VenueCreditConsumer.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/transfer/TransferService.java`, `TransferCommandHandler.java`, `TransferConfirmationService.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/domain/webhook/TransferNoticeService.java`
- `custody-service/custody-service/src/main/java/com/cryptoswap/custody/application/job/TransferConfirmationOverdueJob.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/application/controller/funding/InternalFundingAddressController.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/domain/depositwatch/DepositCreditService.java`, `DepositWatchCommandHandler.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/application/job/DepositCreditPollJob.java`
- Business tests: `ExchangeSweepBusinessTest` (`shouldAskVenueServiceForTheCreditOfACompletedSweep`, `shouldRecordTheSweepInTheLedgerOnceTheVenueCreditedIt`, `shouldAnswerDelayedAndRequestNoSweepWhenVenueServiceRefusesTheFundingAddressRead`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
