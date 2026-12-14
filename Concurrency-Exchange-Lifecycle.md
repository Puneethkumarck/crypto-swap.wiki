# P3 Exchange lifecycle

**Concern:** each step that moves coins is a Kafka request that may be delivered more than once, to any instance of the acting service, while the vendor call it makes can be slow or die halfway. One Workflow per Exchange ID decides the order of the steps.

**Path:** deposit seen, posted and screened; sweep to the Venue; Venue credit; Venue Orders; payout; or refund, return, holding move, and the Deposit Address cooldown.

**Initiators:** P1 (Workflow start through the outbox), P2 (deposit notifications). **Depends on:** P4 (Postings), P6 (Venue credits and withdrawal results, found by polling), P7 (address release). **Feeds:** P5 (Status changes).

## Level 2

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  subgraph EXC["exchange-service [Container: Spring Boot]"]
    XREL["Exchange Outbox relay<br/>[Processing unit: Namastack poller, every 2 s]<br/>Starts, signals, publishes; retries for ever"]:::component
    WF["Exchange Workflow<br/>[Processing unit: Temporal Workflow, ID = Exchange ID]<br/>Waits, timers, signals by reference"]:::component
    XWF["Extra Deposit Workflow<br/>[Processing unit: Temporal Workflow, one per extra deposit]"]:::component
    ACT["Workflow Activities<br/>[Processing unit: Temporal Activity worker]<br/>Stage and request in one transaction"]:::component
    RC["Result Consumers<br/>[Processing unit: Kafka consumer group exchange-service]<br/>9 bindings, one record per poll"]:::component
    TEX[("exchange<br/>[Store: table, optimistic version]")]:::store
    TOUT[("exchange_outbox_record<br/>[Store: table]")]:::store
  end

  TMP["Temporal<br/>[Container: workflow engine]<br/>Task queue exchange-workflow"]:::infra

  KREQ[("custody.transfer-requests.v1<br/>venue-watch-deposit-commands<br/>venue-place-order-commands<br/>venue-withdraw-commands<br/>compliance-deposit-screening-requests<br/>compliance-address-screening-requests<br/>[Topic]")]:::store
  KRES[("custody.transfer-results.v1<br/>venue-venue-order-status-notifications<br/>compliance-deposit-screening-results<br/>compliance-address-screening-results<br/>[Topic]")]:::store

  subgraph CUC["custody-service [Container: Spring Boot]"]
    TXE["Transfer Executor<br/>[Processing unit: Kafka consumer group custody-service]<br/>requestTransfer, claim 30 s"]:::component
    TTR[("transfer<br/>[Store: table, unique reference, claimed_until]")]:::store
  end

  subgraph VEC["venue-service [Container: Spring Boot]"]
    VW["Deposit Watch intake<br/>[Processing unit: Kafka consumer group venue-service]<br/>watchDeposit"]:::component
    VO["Venue Order Executor<br/>[Processing unit: Kafka consumer group venue-service]<br/>placeVenueOrder, claim 30 s"]:::component
    VWD["Withdrawal Executor<br/>[Processing unit: Kafka consumer group venue-service]<br/>withdraw, claim 30 s"]:::component
    TVE[("deposit_watch, venue_order,<br/>venue_withdrawal<br/>[Store: tables, unique reference]")]:::store
  end

  subgraph COC["compliance-service [Container: Spring Boot]"]
    SC["Screening Consumers<br/>[Processing unit: Kafka consumer group compliance-service]<br/>deposit and address screening"]:::component
    TSC[("deposit_screening, address_screening<br/>[Store: tables, unique reference]")]:::store
  end

  RELAYS["custody, venue and compliance outbox relays<br/>[Processing unit: Namastack poller in each service]<br/>5 retries, then FAILED"]:::component
  BG["BitGo<br/>[External system]"]:::external
  BN["Binance<br/>[External system]"]:::external
  DI["Didit<br/>[External system]"]:::external
  P2["P2 Deposit intake<br/>[Data pipeline]"]:::container
  P4["P4 Ledger posting<br/>[Data pipeline]"]:::container
  P5["P5 Notices<br/>[Data pipeline]"]:::container
  P6["P6 Vendor polling<br/>[Data pipeline]"]:::container
  P7["P7 Deposit Address pool<br/>[Data pipeline]"]:::container

  XREL -- "Start, signal-with-start, operator signals [gRPC]" --> TMP
  TMP -- "Workflow tasks" --> WF
  TMP -- "Workflow tasks" --> XWF
  WF -- "Schedule Activity" --> TMP
  TMP -- "Activity tasks" --> ACT
  ACT -- "Stage change" --> TEX
  ACT -- "Request, same transaction" --> TOUT
  XREL -- "Poll NEW records" --> TOUT
  XREL -- "Requests keyed by Exchange ID [Kafka]" --> KREQ
  XREL -- "Posting requests [Kafka]" --> P4
  XREL -- "Status changes [Kafka]" --> P5
  XREL -- "Address release [Kafka]" --> P7

  KREQ -- "RequestTransferCommand" --> TXE
  KREQ -- "WatchDepositCommand" --> VW
  KREQ -- "PlaceVenueOrderCommand" --> VO
  KREQ -- "WithdrawCommand" --> VWD
  KREQ -- "Screening requests" --> SC
  TXE -- "Claim, send attempt, outcome" --> TTR
  TXE -- "Look-up, send under sequenceId [HTTPS]" --> BG
  VW -- "Open watch" --> TVE
  VO -- "Claim, placement, fill" --> TVE
  VO -- "Find or place by client order ID [HTTPS]" --> BN
  VWD -- "Claim, send attempt" --> TVE
  VWD -- "History look-up, withdraw [HTTPS]" --> BN
  SC -- "Screen [HTTPS]" --> DI
  SC -- "Decision" --> TSC
  TTR -- "Outbox, same transaction" --> RELAYS
  TVE -- "Outbox, same transaction" --> RELAYS
  TSC -- "Outbox, same transaction" --> RELAYS
  RELAYS -- "Results keyed by Exchange ID [Kafka]" --> KRES
  TVE -- "Open watches and withdrawals" --> P6
  P6 -- "Credits, withdrawal results [Kafka]" --> RC
  P2 -- "Deposits, drops, send confirmations [Kafka]" --> RC
  P4 -- "Posting results [Kafka]" --> RC
  KRES -- "One record per poll" --> RC
  RC -- "Signal by reference [gRPC]" --> TMP
```

| Shape / style | Meaning |
|---|---|
| Teal rectangle, `[Processing unit: ...]` | Something triggered on its own |
| Green cylinder | Data collection: `[Store: table]` or `[Topic]`; a cylinder that lists several topics groups them by direction |
| Teal box outside the containers | The three services' outbox relays drawn once; each runs inside its own service and reads only that service's outbox table |
| Amber | Platform runtime |
| Dashed border | External system |
| Blue rectangle | Another pipeline |
| Edge label | The data element, and the transport when it leaves the container |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Exchange Outbox relay | Namastack fixed poll every 2 s, 20 a batch | One instance per outbox partition (256 partitions over live instances, `exchange_outbox_instance`, `exchange_outbox_partition`) | One Exchange's records in order: start before signals, request before the next request | Record key: Exchange ID; Deposit Address for money no Exchange holds (`infrastructure/stream/OutboxEventPublisher.java`) | A record completes after the Kafka send returns (`sync: true`) or the Temporal call returns (`ExchangeOutboxHandler.handle`) | Retries for ever, 1 s doubling to 1 min (`max-retries: 2147483647`), so a committed Exchange always gets its Workflow (ADR-0024). A start that finds the Workflow running counts as done (`REJECT_DUPLICATE`, `WorkflowExecutionAlreadyStarted`). A record that keeps failing holds every later record of its Exchange; `outbox.records` shows it |
| Exchange Workflow | Started by the relay; woken by signals, timers and Activity results | No, for one Exchange: one Workflow ID, one Workflow task at a time. Different Exchanges run in parallel on any instance | Steps in order; a result applies only to the reference awaited; a timer and a signal in the same task decided from what was queued (learnings #33, #39) | Workflow ID = Exchange ID | Temporal records each Workflow task in the history; the Workflow writes nothing itself | Signals append to per-kind lists (`ExchangeWorkflowImpl` `postingResults`, `transferResults`...) and `first(results, answers)` picks the one for the awaited reference, so a redelivered or stale signal is ignored. Each wait has a timeout (`posting-timeout` and `screening-timeout` 30 min, `sweep-timeout` 2 h, `venue-credit-timeout` 2 h, `venue-order-timeout` 30 min, `payout-timeout` 2 h, `refund-timeout` 2 h); then the Exchange stops for an operator and a late result is still applied. Durable timers: 24 h deposit window, 7 d late-deposit window, 24 h approval, 7 d holding move, 7 d address cooldown. A deploy that changes a recorded step takes a `Workflow.getVersion` branch (ADR-0030). State lives in Temporal's history |
| Extra Deposit Workflow | Signal-with-start from the relay (`TemporalExtraDepositWorkflowSignals.changed`) | No, per Workflow ID `extra-deposit-` plus Exchange ID and a hash of the transfer | Its own steps; results match references of the form Exchange ID, `X` and a hash, step, number | Workflow ID per extra deposit | As above | `ALLOW_DUPLICATE_FAILED_ONLY`: a repeat start of a closed Workflow is logged and ignored. Same reference matching |
| Workflow Activities | Activity tasks on `exchange-workflow` | Yes: any instance, and two Activities of one Exchange when `Async.procedure` branches run together; Guest and operator requests also write the row (P1) | One Stage change at a time per Exchange; the request and its Stage commit together (ADR-0024) | Exchange ID (the row) | Each request Activity writes the Stage and the outbox record in one transaction and returns after commit. Reads of other services (funding address, fresh terms, fee estimate) happen before it, outside the transaction | StartToClose 30 s; retries 1 s doubling to 1 min with no attempt limit, except the sweep request and fee-estimate reads, 10 attempts (`ExchangeWorkflowImpl` `ACTIVITY`, `SWEEP_REQUEST`, `FEE_ESTIMATE_REQUEST`). `exchange` has `@Version`; a lost race is a retryable `ConcurrentChangeException`. A rerun after commit finds the Stage already moved and changes nothing; the reference comes from the Exchange ID and Stage, so a repeated publish carries the same reference. Worker options are the SDK defaults |
| Result Consumers | Records on the 9 bindings `depositNotification`, `depositDropped`, `postingResult`, `depositScreeningResult`, `addressScreeningResult`, `transferResult`, `venueCredit`, `venueOrderResult`, `withdrawalResult`, group `exchange-service` | One thread per binding per instance; one instance per partition | Per Exchange per topic only; no order across topics | Kafka record key: Exchange ID (Deposit Address for unassigned money) | Offset after the signal returns; a few routes first write in their own transaction (Unassigned Deposits, Write-offs, extra deposits) | 5 attempts, waits 1, 3, 9, 27 s, `max.poll.records: 1`, `max.poll.interval.ms` 15 min (`application.yml`). A Workflow not yet started is retried; a closed one drops the signal (`TemporalExchangeWorkflowSignals.dropIfClosed`). Not retryable faults go to `-dlq` at once |
| Transfer Executor | `custody.transfer-requests.v1`, group `custody-service` | One thread per instance; a redelivery can reach another instance while a dead delivery's claim is live | One send per transfer reference | Kafka key: Exchange ID, or Deposit Address for `RETURN_DEPOSIT` | Three short transactions: record and claim (`TransferCommandHandler.record`), `send_attempted_at` just before the send, outcome with its outbox record. None spans the BitGo call (ADR-0022) | Claim 30 s outlasts 3 calls of 7 s; 5 attempts with waits 1, 3, 9, 27 s outlast the claim, one record per poll (`application.yml`). A live claim throws retryable `TransferRaceException`. After an attempt, the send is first looked up by `sequenceId`. A settled reference is answered with nothing. Unclear outcomes stay in flight and dead-letter to `custody.transfer-requests.v1-dlq` |
| Deposit Watch intake | `venue-watch-deposit-commands`, group `venue-service` | One thread per instance | One watch per reference | Kafka key: Exchange ID | Watch row in one transaction; no event (`DepositWatchCommandHandler.handle`) | Unique reference; a repeat is logged and ignored; a concurrent insert loses on the unique key as retryable `DepositWatchRaceException`. 3 attempts, 1 s then 2 s. The credit is found by P6 |
| Venue Order Executor | `venue-place-order-commands`, group `venue-service` | As the Transfer Executor | One placement per reference | Kafka key: Exchange ID | Record and claim; placement attempt; fill or rejection with its outbox record, each its own transaction (`VenueOrderCommandHandler`) | Claim 30 s against 4 Binance calls of 7 s; 5 attempts, waits 1, 3, 9, 27 s, one record per poll. After an attempt it never places again: it looks the order up by client order ID and dead-letters when Binance shows none (`VenueOrderService.handle`) |
| Withdrawal Executor | `venue-withdraw-commands`, group `venue-service` | As above | One withdrawal per reference | Kafka key: Exchange ID | Record and claim; send attempt with the claim restarted; acceptance with its outbox record (`WithdrawalCommandHandler`). Completion is found by P6 | Claim 30 s, kept after a send whose outcome is unknown. 5 attempts, waits 2, 6, 18, 54 s; the last wait outlasts the claim. Before a resend it queries the history by `withdrawOrderId` and resends only inside Binance's query window (`WithdrawalService`, `mayResendAt`). A resend refused, or a look-up that fails, dead-letters |
| Screening Consumers | `compliance-deposit-screening-requests` and `compliance-address-screening-requests`, group `compliance-service` | One thread per binding per instance. The same key stays on one partition, so two deliveries of one reference overlap only across a rebalance | One decision per reference | Kafka key: Exchange ID | Didit is asked first, outside a transaction; then the decision and its outbox record commit together (`DepositScreeningRequestedEventHandler`) | Unique reference: the loser of a race gets `DuplicateScreeningReferenceException` and changes nothing. A repeat of a recorded reference publishes nothing, so the Workflow asks again under the next number. 3 attempts, 1 s apart; up to 10 records per poll, sized to stay under `max.poll.interval.ms` |
| Service outboxes and relays (custody, venue, compliance) | Namastack poll every 2 s | One instance per outbox partition | Per key, in order, until a record fails for good | Exchange ID, or Deposit Address in custody-service | A record completes after the synchronous send | 5 retries, then FAILED, logged and counted. The FAILED record keeps `completed_at` empty, so every later record of its key waits behind it, and the lost result is not sent again. The Workflow sees only its wait's timeout |
| Dead-letter consumers | `-dlq` and `-dlt` topics, groups `<service>-dead-letters` | One thread per instance | None | Placed by key (`DlqPartitionFunction`) | Offset after the log line | Log and count only |

## Narrative

The Exchange Workflow runs once per Exchange ID. Temporal gives each execution one Workflow task at a time, so the Workflow code needs no locks, whichever instance runs it. It moves an Exchange forward only through Activities, and each Activity that asks another service for work writes the Stage and the request in one transaction. The request leaves through the outbox, keyed by the Exchange ID, so the acting service sees one Exchange's requests in the order they were committed.

Every request carries a reference built from the Exchange ID and the step. Kafka may deliver it twice, and the relay may publish it twice if it crashes after the send. The acting service stores the reference under a unique key and answers a repeat with nothing new. Where the effect is a vendor send, a claim committed before the call keeps a second delivery out while the first is alive, and the vendor's own key, or a look-up, stops a second send after a delivery died. The claim and the retries are sized together: one delivery's vendor calls fit inside the claim, and the consumer's retries last longer than the claim, so the last attempt reaches the look-up rather than the dead-letter topic.

Results come back on several topics. Kafka orders each topic per key, but nothing orders one topic against another, and a result can even arrive before the Workflow waits for it. The consumer signals the Workflow, Temporal queues the signal, and the Workflow keeps it in a list until it waits on that reference. A redelivered result matches a reference already applied and is ignored.

Each wait has a timeout. Past it, the Exchange stops for an operator and the Guest is told it takes longer than usual. The operator's retry after a timeout republishes the same reference, which repairs a request that was lost. It does not repair a result that was lost: the acting service has settled that reference and publishes nothing. custody-, venue- and compliance-service give up an outbox record after 5 retries, 31 s of back-off plus the send waits. A short Kafka outage there can lose a result, and every later result of that Exchange from that service waits behind it.

The Activities are where instances meet. Two Activities of one Exchange can run at once on two instances, when the Workflow follows a Posting in an `Async.procedure` while the main path goes on, and a Guest or operator request can write the same row. The row's version turns each collision into a retry.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
