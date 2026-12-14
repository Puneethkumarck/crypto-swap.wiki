# P6 Vendor polling and reconciliation

**Concern:** every instance schedules every job. ShedLock lets one run at a time, but only for 10 minutes, and some job state lives in memory on the instance that ran it.

**Initiator:** the schedulers. **Depends on:** P3 (it opens the deposit watches and withdrawals these jobs poll). **Feeds:** P3 (Venue credits and withdrawal results), P2 (registered BitGo webhooks), operators (overdue alerts).

Binance sends no webhook for deposits or withdrawals, so venue-service polls. BitGo does send webhooks, so custody-service only keeps them registered and alerts on sends that do not confirm. exchange-service's creation-attempt cleanup is in P1.

## Level 2

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  CLK["Schedules<br/>[Container: platform, Spring scheduler]<br/>On every instance"]:::infra

  subgraph VEC["venue-service [Container: Spring Boot]"]
    DCP["Deposit credit poll<br/>[Processing unit: scheduled job, ShedLock depositCreditPollTask]<br/>Deposit Watch, every 30 s"]:::component
    WCP["Withdrawal confirmation poll<br/>[Processing unit: scheduled job, ShedLock withdrawalConfirmationPollTask]<br/>Withdrawal Executor, every 30 s"]:::component
    VREL["Venue Outbox relay<br/>[Processing unit: Namastack poller, every 2 s]"]:::component
    TDW[("deposit_watch<br/>[Store: table, optimistic version]")]:::store
    TVW[("venue_withdrawal<br/>[Store: table, optimistic version]")]:::store
    TVO[("venue_outbox_record<br/>[Store: table]")]:::store
    TVL[("shedlock<br/>[Store: table]")]:::store
  end

  subgraph CUC["custody-service [Container: Spring Boot]"]
    WHR["Webhook reconciliation<br/>[Processing unit: scheduled job, ShedLock transferWebhookReconciliationTask]<br/>Custody Jobs, every 10 min"]:::component
    OVD["Confirmation overdue alert<br/>[Processing unit: scheduled job, ShedLock transferConfirmationOverdueTask]<br/>Custody Jobs, every 5 min"]:::component
    TTR[("transfer<br/>[Store: table]")]:::store
    TCL[("shedlock<br/>[Store: table]")]:::store
  end

  BN["Binance<br/>[External system]"]:::external
  BG["BitGo<br/>[External system]"]:::external
  KCR[("venue-deposit-watch-status-notifications<br/>[Topic]")]:::store
  KWR[("venue-withdrawal-status-notifications<br/>[Topic]")]:::store
  P3["P3 Exchange lifecycle<br/>[Data pipeline]"]:::container
  OPS(["Operator<br/>[Persona]"]):::person

  CLK -- "Fixed delay" --> DCP
  CLK -- "Fixed delay" --> WCP
  CLK -- "Fixed delay" --> WHR
  CLK -- "Fixed delay" --> OVD
  DCP -- "Take lock" --> TVL
  WCP -- "Take lock" --> TVL
  DCP -- "Next page of open watches" --> TDW
  DCP -- "Deposit history [HTTPS]" --> BN
  DCP -- "Credit or failed check, with event" --> TVO
  WCP -- "Next page of accepted withdrawals" --> TVW
  WCP -- "Withdrawal history [HTTPS]" --> BN
  WCP -- "Completed, failed or parked, with event" --> TVO
  VREL -- "DepositCreditedEvent [Kafka]" --> KCR
  VREL -- "WithdrawalSettledEvent [Kafka]" --> KWR
  KCR -- "venueCredited signal" --> P3
  KWR -- "payoutSettled signal" --> P3
  WHR -- "Take lock" --> TCL
  OVD -- "Take lock" --> TCL
  WHR -- "List and add transfer webhooks [HTTPS]" --> BG
  OVD -- "Accepted sends past deadline" --> TTR
  OVD -- "ERROR log once per transfer" --> OPS
```

| Shape / style | Meaning |
|---|---|
| Teal rectangle, `[Processing unit: ...]` | Something triggered on its own |
| Green cylinder | Data collection: `[Store: table]` or `[Topic]` |
| Amber | Platform runtime |
| Dashed border | External system |
| Edge label | The data element, and the transport when it leaves the container |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Deposit credit poll | Fixed delay PT30S after PT30S (`application.yml` `schedule.deposit-credit-poll`) | Not while the lock holds: ShedLock `depositCreditPollTask`, `lockAtMostFor` PT10M. A run of 100 watches at up to 7 s each can reach 700 s, so another instance may then start | A credit is reported once and never lost: no deadline, a pending answer counts nothing, a Venue-wide failure stops the run (ADR-0021) | n/a: the job owns the whole table. Paging uses a cursor of the last watch asked | Each credit or failed check is its own transaction with its outbox record (`DepositWatchCommandHandler.credit`, `recordFailedCheck`) | A watch is changed only while `isWatching`, and the row has `@Version`, so two runs cannot credit twice; the loser's exception is logged and the run goes on. The cursor is an `AtomicReference` on the instance (`DepositCreditService`), so each instance pages from where it last stopped |
| Withdrawal confirmation poll | Fixed delay PT30S after PT30S | As above, `withdrawalConfirmationPollTask` | "Failed" is published only when Binance says so; a withdrawal whose answers stay unusable is PARKED at 5 failed checks and publishes nothing (ADR-0021) | n/a; cursor as above | Completion, failure or park with its outbox record, one transaction each (`WithdrawalCommandHandler.complete`, `failConfirmation`, `recordFailedCheck`) | Changes only while `isAwaitingConfirmation`, with `@Version`; the cursor is per instance (`WithdrawalConfirmationService`) |
| Venue Outbox relay | Poll every 2 s | One instance per outbox partition | Per Exchange in order | Exchange ID (`venue` `OutboxEventPublisher`) | After the synchronous Kafka send | 5 retries, then FAILED and counted; later records of the key wait behind it. A lost credit or withdrawal result shows only as the Workflow's `venue-credit-timeout` or `payout-timeout` (2 h) |
| Webhook reconciliation | Fixed delay PT10M after PT10S | Not while the lock holds, `transferWebhookReconciliationTask`, PT10M | Each wallet has a webhook at 0 confirmations and at each Asset's required count; each holding wallet one at 0 | n/a | No database writes; each BitGo add is its own call | Adds only the webhooks that are missing, so a repeat run adds nothing. A failed run sets the `transfer.webhooks.reconciliation.failed` gauge to 1, held in memory on the instance that ran it (`TransferWebhookReconciliationJob`) |
| Confirmation overdue alert | Fixed delay PT5M after PT1M | Not while the lock holds, `transferConfirmationOverdueTask`, PT10M | One ERROR alert per overdue send | n/a; pages of 100 by transfer | One transaction per transfer (`TransferCommandHandler.alertOverdue`) | The transfer records that it was alerted, so the next run skips it; a failure to record is counted and stops after `max-attempts` 5 (`TransferOverdueService`) |

## Narrative

Each service schedules its jobs on every instance. ShedLock, on a `shedlock` table in the service's database and on the database clock, lets one instance run a job at a time. No job sets `lockAtLeastFor`, and each instance counts its own fixed delay, so with N instances a job may run up to N times per period, one run after another. For the venue polls that means up to N Binance rounds every 30 s. The lock lasts at most 10 minutes. The custody jobs finish well inside that. The venue polls may not: each run asks Binance about up to 100 items, one call each, and a call can take 7 s before it times out, more if a body stalls, since the Binance client's body read is not bounded (learnings, #25 and #91). A run past 10 minutes lets another instance start the same poll. That is safe for money, because a credit or a completion changes a row only in its open status and under its version, but it doubles calls to Binance and can earn a rate limit, which every watch then waits out.

A poll stops at the first Venue-wide failure and counts nothing against any item, so an outage costs one call per run (ADR-0021). Items that never settle do not block the rest: the cursor moves past them. The cursor lives in memory, so with several instances each keeps its own, and an instance that has not run for a while starts from where it stopped. Every item is still reached, but not evenly.

A result these jobs publish travels through venue-service's outbox, which gives up after 5 retries and then holds back that Exchange's later venue results too. The Workflow would then wait until its 2-hour timeout and stop the Exchange for an operator, and the poll will not publish again because the item is no longer open.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
