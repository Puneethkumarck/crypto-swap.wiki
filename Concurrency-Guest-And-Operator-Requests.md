# P1 Guest and operator requests

**Concern:** Guests, operators and the Exchange Workflow's Activities can write the same `exchange` row at the same time, on any instance. Parallel creations from one IP also overlap.

**Initiators:** Guest (through the website), Operator (Ops Console), the creation-attempt cleanup schedule. **Feeds:** P3 (Workflow start and action signals, through the outbox), P4 (Write-off Postings), P5 (Status changes), P7 (Deposit Address reservation).

## Level 2

![P1 Guest and operator requests as one lane per exchange-service processing unit: creation, Guest action, Ops Console, attempt cleanup, and the outbox to P3](img/conc_guest_and_operator_requests.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step. Numbers order the steps within a lane and match the table below; lanes run side by side |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| Lane per processing unit | One exchange-service unit and what it touches, left to right; a unit with more steps wraps to a second row. A column is not a moment. Lanes run at the same time, on any instance |
| Card colour | Yellow: Guest or Operator. Blue: website. Teal: Ingress. Green: tables, custody- and venue-service. Amber: compliance-service. Purple: the next pipeline |
| Containers | website is a Next.js 16 container; exchange-, custody-, venue- and compliance-service are Spring Boot containers; Ingress is a platform container |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | Guest → Exchange Form submit (website, Next.js 16; browser session) | Pair, amount, addresses | in the browser |
| 2 | Exchange Form submit | Makes the idempotency key and action secret | in the browser |
| 3 | Exchange Form submit → Ingress (platform) → Creation request (HTTP request, WebAsyncTask 15 s; Guest API, Creation Guard, Estimator) | Create with idempotency key; `/v1/guest/**` | HTTP |
| 4 | Creation request → `exchange_creation_request` (unique channel and idempotency key) | Bind key to Exchange ID | MySQL |
| 5 | Creation request → `exchange_creation_attempt` | Attempt, own transaction | MySQL |
| 6 | Creation request → venue-service (Venue terms for an Estimate) | Terms | HTTP |
| 7 | Creation request → custody-service (address checks; reservation in P7) | Validate addresses | HTTP |
| 8 | Creation request → compliance-service (address screening, review decisions) | Screen Recipient and Refund Address | HTTP |
| 9 | Creation request → `exchange` (optimistic version), `exchange_outbox_record` | Exchange record; Workflow start entry, same transaction | MySQL |
| 10 | Guest → Status Page poll loop (website, browser session) | Opens status page | in the browser |
| 11 | Status Page poll loop | One read in flight, answers numbered | in the browser |
| 12 | Status Page poll loop → Ingress → Guest action request (HTTP request; Refund Address, approval, view) | Read Status, act with action secret; `/v1/guest/**` | HTTP |
| 13 | Guest action request → `exchange`, `exchange_outbox_record` | Stage change; signal entry, same transaction | MySQL |
| 14 | Operator → Ops Console request (HTTP request; Operator Key Filter, Ops Console API) | `/ops/v1/**` with operator key | HTTP |
| 15 | Ops Console request → compliance-service | Decision first | HTTP |
| 16 | Ops Console request → `exchange`, `exchange_operator_action`, `exchange_outbox_record` | Change; audit row and signal or request entry, same transaction | MySQL |
| 17 | Creation attempt cleanup (scheduled job, ShedLock; E19 Exchange Jobs, every 10 min) → `shedlock` | Lock `creationAttemptCleanupTask` | MySQL |
| 18 | Creation attempt cleanup → `exchange_creation_attempt` | Delete past window | MySQL |
| 19 | `exchange_outbox_record` → P3 Exchange lifecycle | Start, signals, Status changes | outbox relay |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Exchange Form submit (W1) | Guest presses create | Yes: a double click or a retry after a timeout sends the same body again | One Exchange per creation | n/a: one browser | n/a: the browser commits nothing | The browser makes one idempotency key per creation (`website/src/exchange/creation-secrets.ts`); a resend reuses it. State in the browser only |
| Status Page poll loop (W2) | Timer in the page; Guest actions | A read and an action on the same page | Show no answer older than one already shown | n/a | n/a | Each request is numbered when sent and an older answer is dropped (`ExchangeStatus` `isNews`, learnings #31). One read in flight per loop |
| Creation request (U1) | `POST /v1/guest/exchanges` | Yes: any number, on any instance, including two with the same key | One Exchange per idempotency key; Exchange record and Workflow start together | n/a for HTTP. Data is scoped by idempotency key, then by Exchange ID | `exchange_creation_request` commits first (unique key; a loser reads the winner, `CreationRequestRepositoryAdapter.bind`). The attempt row commits in its own transaction (`REQUIRES_NEW`). The Exchange and its `ExchangeWorkflowStart` outbox record commit together (`ExchangeCommandHandler.create`); the answer follows | A replay with the same key finds the bound Exchange ID and returns the recorded Exchange (`ExchangeCreationService.create`). The address reservation is idempotent on the Exchange ID (P7); screening uses a reference built from the Exchange ID. A concurrent duplicate insert answers as a replay (`ExchangeAlreadyExistsException`). The 15 s budget (`creation-timeout`) answers 503 and Spring cancels the task with an interrupt (`CallableInterceptorChain.cancelTask`), so the work may stop part way; what already committed stays, and a replay with the same key picks it up. Shared state: MySQL |
| Guest action request (U2) | Refund Address, approval, view, action-link reissue | Yes: with other Guest requests, operators and Activities on the same Exchange | One Stage change at a time per Exchange | n/a for HTTP; the row is the Exchange | The Stage change and its signal entry (`RefundAddressSignalEntry`, `ApprovalSignalEntry`) commit together; the relay signals after commit | `exchange` has `@Version`. A lost race answers 409 `CSW-EXC-0022`, retryable (`ConcurrentChangeException`). Handlers re-check the field inside the transaction (learnings #42). The action secret hash is checked on every action (ADR-0009) |
| Ops Console request (U3) | Operator calls `/ops/v1/**` | Yes: with Guests, other operators and Activities | The decision must be recorded in compliance-service before the Workflow applies it (ADR-0014); local refusals run first (learnings #169) | n/a for HTTP | The change, the operator-action row and the outbox entry commit together (ADR-0026). The compliance call is earlier and carries an idempotent reference | Same `@Version` guard and 409. A Write-off is scheduled through the outbox, not written in the caller's transaction (`WriteOffDueEntry`, learnings #188). Recovery orders reach the Workflow as `RecoverySignalEntry` and are counted there, so a repeat answers `NONE` |
| Creation attempt cleanup (U4) | `@Scheduled` fixed delay PT10M, first after PT1M (`application.yml` `schedule.creation-attempt-cleanup`) | No: ShedLock `creationAttemptCleanupTask`, `lockAtMostFor` PT10M | None | n/a | One delete statement | A delete of rows past the window is safe to repeat. Lock in `shedlock` |

## Narrative

The browser makes the idempotency key before it creates an Exchange, so a resend after a timeout reuses it. exchange-service binds the key to a new Exchange ID in its own commit. Every later step, the creation-limit record, the screening references and the Deposit Address reservation, is keyed by that Exchange ID. A second request with the same key, on any instance, finds the same ID and replays.

The creation path calls three services synchronously before it writes anything for the Exchange. The address reservation in custody-service commits there first (P7). The Exchange row and the Workflow start entry then commit in one transaction. So an Exchange that exists always gets its Workflow (ADR-0024), but a reserved address does not always get an Exchange. If the write fails, if the 15 s budget cancels the task, or if exchange-service's 5 s read timeout ends a slow reservation, the slot stays with an Exchange ID that never committed until the same key is replayed.

The creation limits are not serialised. `CreationLimiter.admit` records the attempt, then counts recent attempts and open Exchanges. Parallel requests from one IP each see the count from before the others commit their Exchange, so several can pass `max-open-unfunded`. The `creation-limits` spec accepts this (a creation in flight does not count; the rate limit, which the spec requires to hold across concurrent requests, bounds them); see risk 5 in [README.md](Concurrency#top-concurrency-risks) and R8 in [performance-and-scalability.md](Perspectives-Performance-And-Scalability).

After creation, three kinds of writer meet on the `exchange` row: Guest actions, operator actions and the Workflow's Activities (P3). None holds a lock. Each reads, changes and saves under the row's version. The loser of a race gets a retryable conflict: Temporal retries an Activity, and an HTTP caller gets 409 `CSW-EXC-0022`. Each change that the Workflow must hear about writes an outbox entry in the same transaction. The relay turns it into a Temporal signal for that Exchange, in the order of the Exchange's outbox records.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
