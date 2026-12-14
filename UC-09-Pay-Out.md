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

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant WF as Exchange Workflow
  participant ACT as Workflow Activities
  participant OUT as Exchange Outbox
  participant NOT as Notifier
  participant WX as Withdrawal Executor
  participant VOUT as Venue Outbox
  participant RC as Result Consumers
  participant BN as Binance

  WF->>ACT: requestPayout [Temporal Activity]
  ACT->>ACT: payout amount is the net proceeds less the Margin
  alt the payout amount is positive
    ACT->>OUT: Stage PAYOUT_TRIGGERED, Status Sending, WithdrawCommand reference exchangeId:PAYOUT_TRIGGERED, Recipient Address, amount [outbox row, same MySQL transaction]
    ACT-->>WF: ResultWait with EXCHANGE_PAYOUT_TIMEOUT, 2 h
  else zero or less
    ACT-->>WF: no wait, Stage PAYOUT_FAILED, delayed, waits for an operator
  end
  OUT-->>WX: WithdrawCommand key exchangeId [Kafka venue-withdraw-commands]
  WX->>WX: record the withdrawal once per reference, commit a claim
  opt a send was attempted by an earlier delivery
    WX->>BN: GET /sapi/v1/capital/withdraw/history by withdrawOrderId, from the attempt time [HTTPS]
    Note over WX,BN: Listed: accepted, no resend. Not listed: resend only inside the safe window.
  end
  WX->>WX: commit the send attempt
  WX->>BN: POST /sapi/v1/capital/withdraw/apply, withdrawOrderId is the withdrawal's public ID [HTTPS]
  BN-->>WX: accepted with Binance's ID, or refused
  loop WithdrawalConfirmationPollJob every 30 s while the withdrawal is open
    WX->>BN: GET /sapi/v1/capital/withdraw/history [HTTPS]
    BN-->>WX: processing, completed with transaction hash and fee, or failed
  end
  WX->>VOUT: withdrawal COMPLETED, WithdrawalSettledEvent hash and fee [same MySQL transaction]
  VOUT-->>RC: WithdrawalSettledEvent key exchangeId [Kafka venue-withdrawal-status-notifications]
  RC-->>WF: signal payoutSettled reference [Temporal]
  WF->>ACT: applyPayout
  ACT->>OUT: Stage PAYOUT_COMPLETED, Status Finished, ExchangeStatusChangedEvent [outbox row]
  OUT-->>NOT: ExchangeStatusChangedEvent Finished [Kafka exchange-exchange-status-notifications]
  NOT-->>G: what they received and the payout hash, when an email was given [HTTPS Postmark API]
  WF->>ACT: requestPayoutPosting, paid, network fee, Venue fees and Margin, as in UC-21
  WF->>ACT: startCooldown, Deposit Address kept for EXCHANGE_DEPOSIT_ADDRESS_COOLDOWN, 7 days
  WF->>ACT: releaseAddress after the durable timer [Temporal Activity]
  ACT->>OUT: ReleaseDepositAddressCommand, no result awaited [Kafka custody.deposit-address-releases.v1]
```

| Notation | Meaning |
|---|---|
| `->>` | Synchronous call: Temporal Activity, HTTP request or in-process call |
| `-->>` | Reply, or an asynchronous message: a Kafka event, a Temporal signal or an email |
| `[Kafka topic]` | Written through the publisher's transactional outbox, keyed by the Exchange ID (ADR-0014). venue-service topics may carry a `RESOURCE_NAME_PREFIX`. |
| `[outbox row]` | Written in the same MySQL transaction as the Stage change |
| Claim | `claimed_until`, committed before Binance is asked (ADR-0022) |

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
