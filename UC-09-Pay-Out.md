# UC-09 Pay out

**Goal:** withdraw the proceeds, less the Margin, from the Venue to the Guest's Recipient Address, finish the Exchange and record the payout in the Ledger.

| | |
|---|---|
| Primary actor | Exchange Workflow (system) |
| Secondary actors | Binance (withdrawal), Guest (receives coins and an email), Operator (on a stop) |
| Trigger | The conversion leaves no tradable remainder (UC-08) |
| Preconditions | Every Venue Order has a result and its fills are posted. |
| Specs | [exchange-payout](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/exchange-payout/spec.md), [venue-withdrawals](https://github.com/Puneethkumarck/crypto-swap/blob/main/openspec/specs/venue-withdrawals/spec.md) |
| ADRs | [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md), [ADR-0024](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0024-the-exchange-workflow-asks-through-kafka.md), [ADR-0029](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0029-the-deposit-address-release-asks-for-no-result.md) |

## Sequence

![UC-09: the payout is withdrawn from Binance and the Guest is told, as 24 numbered steps](img/uc09_pay_out.svg)

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply, or an asynchronous message: a Kafka event, a Temporal signal or an email |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |
| Kafka topic in a step | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). venue-service topics may carry a `RESOURCE_NAME_PREFIX` |
| Claim | `claimed_until`, committed before Binance is asked (ADR-0022) |

| Step | Detail |
|---|---|
| 1 | Temporal Activity |
| 2 | The payout amount is the net proceeds less the Margin |
| 3 | Stage `PAYOUT_TRIGGERED`, Status Sending, and an outbox row for `WithdrawCommand` (reference `exchangeId:PAYOUT_TRIGGERED`, Recipient Address, amount), in the same MySQL transaction |
| 4 | `ResultWait` with `EXCHANGE_PAYOUT_TIMEOUT`, 2 h |
| 5 | No wait; Stage `PAYOUT_FAILED`, delayed, waits for an operator |
| 6 | Kafka `venue-withdraw-commands`, key `exchangeId` |
| 7 | The withdrawal is recorded once per reference and a claim is committed |
| 8 | `GET /sapi/v1/capital/withdraw/history` by `withdrawOrderId`, from the attempt time (HTTPS) |
| 10 | `POST /sapi/v1/capital/withdraw/apply`; `withdrawOrderId` is the withdrawal's public ID (HTTPS) |
| 12 | `GET /sapi/v1/capital/withdraw/history` (HTTPS) |
| 13 | Completed carries the transaction hash and fee |
| 14 | Withdrawal `COMPLETED` and `WithdrawalSettledEvent` (hash, fee), in the same MySQL transaction |
| 15 | Kafka `venue-withdrawal-status-notifications`, key `exchangeId` |
| 16 | Temporal signal `payoutSettled` with the reference |
| 18 | Stage `PAYOUT_COMPLETED`, Status Finished, and an outbox row for `ExchangeStatusChangedEvent` |
| 19 | Kafka `exchange-exchange-status-notifications` |
| 20 | Only when an email was given: what they received and the payout hash, through the Postmark API (HTTPS) |
| 21 | Paid amount, network fee, Venue fees and Margin, as in UC-21 |
| 22 | The Deposit Address is kept for `EXCHANGE_DEPOSIT_ADDRESS_COOLDOWN`, 7 days |
| 23 | Temporal Activity, after the durable timer |
| 24 | Kafka `custody.deposit-address-releases.v1`; no result is awaited |

## Narrative

Once the conversion is over, an Activity works out the payout: the proceeds of the Venue Orders, net of their Venue fees, less the Margin. It writes `PAYOUT_TRIGGERED` and a `WithdrawCommand` in one transaction, and the Status becomes Sending. venue-service's Withdrawal Executor records the withdrawal once per reference and commits a claim and the send attempt before it asks Binance. Binance does not promise to refuse a repeated `withdrawOrderId`, so the last guard is a look-up of the withdrawal history before any resend (ADR-0022). An accepted withdrawal is followed by `WithdrawalConfirmationPollJob` until Binance reports it completed or failed. The result reaches the Workflow as a `payoutSettled` signal. The Exchange becomes Finished, the Notifier emails the Guest if they gave an email (UC-12), and the payout, its network fee, the Venue fees and the Margin are posted. The Workflow then keeps the Deposit Address for the cooldown and releases it to custody-service's pool, asking for no result (ADR-0029).

## Alternate and error flows

- **Nothing to pay out.** A payout amount of zero or less publishes no request and stops in `PAYOUT_FAILED` (Sending, delayed) for an operator.
- **Refused first send.** Binance refuses: `WithdrawalSettledEvent` FAILED with its reason; `PAYOUT_FAILED`, nothing posted.
- **Unknown outcome.** The look-up fails or is unclear, or the first attempt is too old for the history to show every send: the withdrawal stays in flight, bounded retries end in the dead-letter topic, and nothing is sent again.
- **Failed on Binance after acceptance.** Reported FAILED by the poll; `PAYOUT_FAILED`.
- **Poll failures.** A Binance outage counts nothing; failures specific to one withdrawal park it after 5.
- **Timeout.** No result in 2 h: `PAYOUT_FAILED`, delayed. A late result is still applied. The operator's retry repeats the same reference (UC-18).
- **Return instead.** From a failed payout an operator can choose RETURN: the proceeds are sold back to the Asset sent, and the deposit is returned from the Venue to the screened Refund Address.
- **Payout Posting refused.** The Exchange stays Finished in `PAYOUT_POSTING_FAILED`, and an operator must record it (UC-21).
- **Another transfer keeps the address.** A later deposit seen during the cooldown holds the Deposit Address instead of releasing it.

## Postconditions

- The coins are at the Recipient Address, and the Exchange is Finished (`PAYOUT_POSTING_COMPLETED`).
- The Ledger holds the payout, its network fee, the Venue fees and the Margin.
- After the cooldown the Deposit Address goes back to custody-service's pool.

## Observed in

- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/ExchangeWorkflowImpl.java` (`payOut`, `postPayout`, `coolDown`, `keepOrRelease`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/infrastructure/workflow/PayoutActivitiesImpl.java`, `PayoutPostingActivitiesImpl.java`, `CooldownActivitiesImpl.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/exchange/ExchangeCommandHandler.java` (`requestPayout`, `applyPayout`, `requestPayoutPosting`)
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/application/stream/WithdrawalResultConsumer.java`
- `exchange-service/exchange-service/src/main/java/com/cryptoswap/exchange/domain/notice/ExchangeStatusChangedHandler.java`, `NoticeComposer.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/domain/withdrawal/WithdrawalService.java`, `WithdrawalConfirmationService.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/application/job/WithdrawalConfirmationPollJob.java`
- `venue-service/venue-service/src/main/java/com/cryptoswap/venue/infrastructure/client/binance/BinanceWithdrawalAdapter.java`
- Business tests: `ExchangePayoutBusinessTest` (`shouldPayOutTheProceedsLessTheMarginShowThemAndRecordThePayout`, `shouldReleaseTheDepositAddressOnceTheCooldownEndsWithNoStatusChangeAfterFinished`, `shouldEmailTheGuestWhatTheyReceivedOnceFinished`, `shouldAnswerSendingAndDelayedAndPostNothingWhenTheWithdrawalFails`)

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
