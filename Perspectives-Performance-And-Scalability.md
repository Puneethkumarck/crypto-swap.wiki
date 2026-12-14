# Performance and scalability perspective

**Review question:** does each time bound hold at today's workload and at a multiple of it, and what limits growth?

**Scope:** the Guest's synchronous routes (Estimate, creation, status), the vendor claims and polls, the Deposit Address pool, and scale-out across instances and partitions. crypto-swap v1 is **not deployed** (README). There is no workload, no measurement and no load test. Every number below is a configuration default or arithmetic on one.

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14. Legend in [README.md](Perspectives#how-to-read-a-review).

## Sub-questions

| ID | Sub-question | Requirements | Verdict |
|---|---|---|---|
| PS-1 | Is there a time target (p95) and a stated workload to test against? | R1, R2 | unverified |
| PS-2 | Do the Guest's synchronous paths finish inside their own budgets, and leave nothing behind when a dependency is slow? | R3, R4, R9, R10 | missed |
| PS-3 | Do vendor claims and scheduled jobs keep their time bounds as load grows? | R5, R6 | missed |
| PS-4 | What caps throughput as Guests grow, and can it be raised? | R7, R8 | unverified |

## Views used

| View | File | Why |
|---|---|---|
| Concurrency | [README.md](Concurrency), [deposit-address-pool.md](Concurrency-Deposit-Address-Pool), [vendor-polling-and-reconciliation.md](Concurrency-Vendor-Polling-And-Reconciliation) | Claims, ShedLock, partitions, instance effects |
| Deployment | [l3-production-target.md](Deployment-L3-Production-Target) | Instances and platform, all open |
| Information | [custody-service.md](Information-Custody-Service) | The pool table and its capacity |
| Operational | [uc-01](UC-01-Get-An-Estimate), [uc-02](UC-02-Create-An-Exchange) | The synchronous Guest paths |

## Requirements

| ID | Requirement | Supplied by |
|---|---|---|
| R1 | Latency target (p95) for Estimate, creation and status page, and the workload it holds at | none stated |
| R2 | Target time from deposit to payout | none stated. ADR-0003 says it is "often well over 20 minutes for BTC", a characteristic, not a target |
| R3 | Connect timeout 2 s, read timeout 5 s, raised only to measured p99 plus 1 s, never above 30 s | Architecture Standards rev 178 (copy 2026-12-02), Timeouts and retries |
| R4 | A vendor's connect plus read timeout ends before the caller's client read timeout | `docs/agents/learnings.md`, #11: an agent rule, not an ADR |
| R5 | A claim outlasts every vendor call one delivery makes, each bounded by its client's timeouts | [ADR-0022](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0022-a-vendor-send-is-held-by-a-claim.md) |
| R6 | A scheduled job runs on one replica at a time | Architecture Standards, Scheduled jobs; Coding Standards rev 153 |
| R7 | Expected Exchanges per day per Asset | none stated |
| R8 | The open-Exchange cap counts committed Exchanges only; the rate limit bounds creations in flight | spec `creation-limits` |
| R9 | Creation answers within the creation budget (`creation-timeout`, 15 s by default), with 503 past it, and leaves no Exchange behind | spec `exchange-creation` |
| R10 | A lost race or a rolled-back creation reuses its pool slot rather than leave an address unused | [ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md) |

## Annotations

| View | Element or relationship | Characteristic | Source, date | Requirement | Verdict |
|---|---|---|---|---|---|
| [uc-02](UC-02-Create-An-Exchange) | E18 to C1, reserve Deposit Address | exchange-service reads with 5 s; custody-service may spend 2 s + 5 s on BitGo for a new address. A slow first assignment times out the caller and leaves the slot assigned to an Exchange ID that never commits; only a retry with the same key reuses it | exchange and custody `application.yml`, concurrency risk 6; 2026-12-14; code default | R4, R10 | missed |
| [uc-02](UC-02-Create-An-Exchange) | E1 create route | `creation-timeout: 15s`; a timeout or 5xx from custody- or compliance-service answers 503 and creates no Exchange | exchange `application.yml`, spec `exchange-creation`; 2026-12-14; code default | R9 | met |
| [uc-01](UC-01-Get-An-Estimate) | V1 Venue terms route `/internal/v1/quotes` | Bounded by a 10 s `WebAsyncTask`; the client reads with 13 s | Learnings #7; 2026-12-14; code default | R3, R4 | met |
| [component-map](Context-Component-Map) | O5 Didit Adapter | 1 s connect, 3 s read, so compliance-service answers before exchange-service's 5 s | compliance `application.yml`; 2026-12-14; code default | R4 | met |
| [concurrency](Concurrency) | V3 Venue Order Executor claim | `VENUE_ORDER_CLAIM` 30 s against 4 Binance calls of up to 7 s (28 s). The Binance client is a bare `Http2Client` whose body read is not bounded | venue `application.yml`, `BinanceFeignConfiguration.java`; 2026-12-14; code default | R5 | missed |
| [concurrency](Concurrency) | V4 Withdrawal Executor claim | 30 s; Binance history lag unknown | ADR-0022 | R5 | unverified |
| [concurrency](Concurrency-Vendor-Polling-And-Reconciliation) | `DepositCreditPollJob`, `WithdrawalConfirmationPollJob` | Up to 100 items per run at up to 7 s each: 700 s worst case, past `lockAtMostFor` of 600 s; a second instance may then run alongside | Concurrency risk 3, job sources; 2026-12-14; code default | R6 | missed |
| [concurrency](Concurrency) | Every scheduled job, N instances | No `lockAtLeastFor`; each instance keeps its own fixed delay, so a job may run up to N times per period | Job sources; 2026-12-14; code | R6 | met |
| [information/custody-service](Information-Custody-Service) | `deposit_address_pool`, C3 | 100 slots per Asset by default. An Exchange holds its address until 7 days after it ends; an unfunded one for 24 h + 7 days + 7 days. So at most about 100 / 7 = 14 finished Exchanges per Asset per day, sustained, before creation is refused; fewer when some expire unfunded | custody `application.yml`, exchange `application.yml` timers; 2026-12-14; derived from code defaults | R7 | unverified |
| [concurrency](Concurrency) | Kafka topics | No partition count declared; one consumer thread per binding; parallel work per topic is the smaller of instances and partitions | Concurrency view; 2026-12-14; code | R7 | unverified |
| [concurrency](Concurrency) | exchange-service Temporal worker | SDK default worker options | Concurrency open question; 2026-12-14; code | R7 | unverified |
| [component-map](Context-Component-Map) | V5 Binance Adapter, polls | Each instance polls every 30 s; Binance rate limits | `??` | R7 | unverified |
| [l3-production-target](Deployment-L3-Production-Target) | Each service's database pool | `DATABASE_POOL_SIZE` 10 per instance | Base `application.yml`; 2026-12-14; code default | R7 | unverified |
| [concurrency](Concurrency#top-concurrency-risks) | E6 Creation Guard | Open-Exchange cap counts committed Exchanges only, so parallel creations can each pass it (concurrency risk 5, which stays listed as a risk). The spec accepts this and bounds it by the rate limit (10 per hour per IP), so the requirement is met; each such creation still holds a Deposit Address | Spec `creation-limits`, concurrency risk 5, [guest-and-operator-requests.md](Concurrency-Guest-And-Operator-Requests); 2026-12-14; code default | R8 | met |

## Conclusions

**PS-1, target and workload: unverified.** No latency target and no expected volume are written anywhere. The deposit-to-payout time is set by block confirmations and the sweep (ADR-0002), not by our code, and no target is given for it.
- Follow-up (gap): ask the owner for p95 targets for the Estimate, creation and the status page, an expected number of Exchanges per day per Asset, and a peak multiple to test.

**PS-2, synchronous budgets: missed.** The Estimate's Venue terms route and the compliance call each finish inside the caller's read timeout, and creation answers 503 inside its 15 s budget. The Deposit Address assignment does not fit: custody-service may take 7 s on BitGo while exchange-service waits 5 s. The Guest gets a clean 503, but the slot stays assigned to an Exchange that never commits, which ADR-0004's slot reuse is meant to prevent.
- Follow-up (gap): bound custody-service's assignment below 5 s, as venue-service bounds its Venue terms route, or raise the custody client timeout with a business test that pins the budget.

**PS-3, claims and jobs under load: missed.** The Venue Order claim has 2 s of margin and the Binance body read is unbounded. A full poll can outlast its ShedLock. Neither moves money twice: a Venue Order is placed at most once, and `@Version` stops a second credit. The cost is dead letters and doubled Binance calls.
- Follow-up (gap): give the Binance client a whole-call deadline, as custody-service's `DeadlineClient` does, then size the claim from it.
- Follow-up (gap): cap a poll run's items so that items times 7 s stays under `lockAtMostFor`, or lengthen the lock.

**PS-4, growth limits: unverified.** The first cap is likely the Deposit Address pool: at the defaults, at most about 14 sustained Exchanges per Asset per day. Raising `DEPOSIT_ADDRESS_POOL_CAPACITY_*` is configuration, but each new address is created at BitGo, whose price is unknown (see [cost.md](Perspectives-Cost)). Partition counts, instance counts and the Temporal worker are not sized.
- Follow-up (view change): record the pool capacity arithmetic in [deposit-address-pool.md](Concurrency-Deposit-Address-Pool).
- Follow-up (gap): once R7 is known, set the pool capacity, the partition count per topic and the instance count, and load-test creation and the polls.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
