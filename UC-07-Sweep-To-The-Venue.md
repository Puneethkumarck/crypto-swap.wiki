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

![UC-07 sequence 1: the sweep is requested and sent, as 23 numbered steps](img/uc07_sweep_to_the_venue_1.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Dashed bar from an outbox or the Result Consumers | An asynchronous message: a Kafka event, written through the publisher's transactional outbox and keyed by the Exchange ID (ADR-0014), or a Temporal signal. venue-service topics may carry a `RESOURCE_NAME_PREFIX` |

| Step | Detail |
|---|---|
| 1 | Temporal Activity, at most 10 attempts |
| 2 | `GET /internal/v1/funding-addresses` with the Asset, over HTTP to the Internal Venue API |
| 3 | `GET /sapi/v1/capital/deposit/address` over HTTPS |
| 4 | `FundingAddressResponse`, fresh on every call |
| 5 | Stage `SWEEP_TRIGGERED`, Status Exchanging, and a `RequestTransferCommand` `SWEEP_TO_VENUE` with reference `exchangeId:SWEEP_TRIGGERED`, as an outbox row in the same MySQL transaction as the Stage change (ADR-0024) |
| 6 | `ResultWait` with `EXCHANGE_SWEEP_TIMEOUT`, 2 h |
| 7 | Kafka `custody.transfer-requests.v1`, key exchangeId |
| 8 | The transfer is recorded once per reference and a claim committed, `claimed_until` now plus 30 s. The claim is committed before the vendor call, so a second delivery sends nothing (ADR-0022) |
| 9 | `GET /api/v2/:coin/wallet/:walletId/transfer/sequenceId/:sequenceId` over HTTPS |
| 10 | Validate the destination, commit `send_attempted_at` |
| 11 | `POST /api/v2/:coin/wallet/:walletId/sendcoins` over HTTPS; `sequenceId` is the transfer's public ID |
| 12 | Send accepted, transfer recorded `ACCEPTED`, no result yet |
| 13 | `POST /webhooks/bitgo/transfers` for the send once it confirms on chain, over HTTPS, to the BitGo Webhook Receiver |
| 15 | `GET /api/v2/:coin/wallet/:walletId/transfer/:transferId`, a send out of our wallet, over HTTPS |
| 16 | `TransferConfirmationService` matches the send by `sequenceId` |
| 17 | Transfer `COMPLETED` and a `TransferSettledEvent` with hash and fee, in the same MySQL transaction |
| 19 | `TransferSettledEvent` `FAILED` with the reason, in the same MySQL transaction |
| 20 | Kafka `custody.transfer-results.v1`, key exchangeId |
| 21 | Temporal signal `transferSettled` with reference and outcome |
| 23 | Stage `SWEEP_COMPLETED`, or `SWEEP_FAILED` for an operator on `FAILED` |

## Sequence 2: the Venue credits the sweep and the Ledger records it

![UC-07 sequence 2: the Venue credits the sweep and the Ledger records it, as 15 numbered steps](img/uc07_sweep_to_the_venue_2.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Dashed bar from an outbox or the Result Consumers | An asynchronous message: a Kafka event, written through the publisher's transactional outbox and keyed by the Exchange ID (ADR-0014), or a Temporal signal. venue-service topics may carry a `RESOURCE_NAME_PREFIX` |

| Step | Detail |
|---|---|
| 1 | Temporal Activity |
| 2 | Stage `VENUE_CREDIT_TRIGGERED` and a `WatchDepositCommand` with reference `exchangeId:VENUE_CREDIT_TRIGGERED`, transaction hash and Asset, as an outbox row in the same MySQL transaction as the Stage change (ADR-0024) |
| 3 | `ResultWait` with `EXCHANGE_VENUE_CREDIT_TIMEOUT`, 2 h |
| 4 | Kafka `venue-watch-deposit-commands`, key exchangeId |
| 6–7 | `DepositCreditPollJob` every 30 s: `GET /sapi/v1/capital/deposit/hisrec` by transaction hash, over HTTPS; pending, or credited with the amount |
| 8 | Watch `CREDITED` and a `DepositCreditedEvent`, in the same MySQL transaction |
| 9 | Kafka `venue-deposit-watch-status-notifications`, key exchangeId |
| 10 | Temporal signal `venueCredited` with reference |
| 12 | Stage `VENUE_CREDIT_COMPLETED` |
| 13 | `VENUE` debit and `CUSTODY` credit plus the network fee, as in UC-21 |
| 14 | Sweep 2 h, credit 2 h or Posting 30 min: `sweepTimedOut`, `venueCreditTimedOut` or `sweepPostingTimedOut` |
| 15 | Stage `SWEEP_FAILED`, `VENUE_CREDIT_FAILED` or `SWEEP_POSTING_FAILED`, delayed |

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
