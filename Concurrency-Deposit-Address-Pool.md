# P7 Deposit Address pool

**Concern:** a Deposit Address has one holder at a time. A reservation may need a new address from BitGo, a vendor call that must not run under a lock, while releases, other reservations and incoming deposits for the same Asset run on other instances.

**Initiators:** P1 (reserve at creation), P3 (release when the cooldown timer fires), P2 (deposit attribution takes the same lock). **Depends on:** BitGo (new addresses).

## Level 2

![P7 Deposit Address pool as numbered steps in five lanes: exchange-service, custody-service, tables, Kafka, BitGo](img/conc_deposit_address_pool.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |
| Lane colour | Blue: exchange-service. Green: custody- and venue-service, and tables. Amber: ledger- and compliance-service. Purple: Kafka, Temporal and other pipelines. Grey: vendors. Yellow: people |
| `DEAD LETTER` card | Where a record goes once its retries are spent; it is off the main path |
| Unnumbered card in a service lane | Another processing unit that touches the same rows at any time, alongside the numbered steps |
| Containers | exchange-service and custody-service are Spring Boot containers |

| # | From → to | What it carries | Transport |
|---|---|---|---|
| 1 | P1 Guest and operator requests → Creation request (HTTP request; Service Clients, read timeout 5 s) | Create | in exchange-service |
| 2 | Creation request → Reservation (HTTP request; Internal Custody API, Deposit Address Pool) | `PUT` deposit-address for Exchange ID | HTTP |
| 3 | Reservation → `deposit_address_pool` (one row per Asset, pessimistic write lock), then `deposit_address` (`claimed_until`, optimistic version) | Lock the Asset row; assign a free slot, claim an abandoned one, or reserve a new slot | MySQL |
| 4 | Reservation → BitGo | Issue a new address, outside the transaction | HTTPS |
| 5 | Reservation → `deposit_address` | Fill in the address | MySQL |
| 6 | Cooldown Activity (Temporal Activity) | Records `releasedAt`, publishes the release | in exchange-service |
| 7 | Cooldown Activity → `exchange_outbox_record` | `ReleaseDepositAddressCommand`, same transaction | MySQL |
| 8 | `exchange_outbox_record` → `custody.deposit-address-releases.v1` | Release, key: Exchange ID | Kafka |
| 9 | `custody.deposit-address-releases.v1` → Release consumer (consumer group `custody-service`) | Release | Kafka |
| 10 | Release consumer → `deposit_address_pool`, `deposit_address` | Lock the Asset row; free the slot the Exchange holds | MySQL |
| 11 | Release consumer → `custody.deposit-address-releases.v1-dlq` | After 3 attempts | Kafka |
| – | Webhook delivery (HTTP request; Deposit Tracker, see P2) → `deposit_address_pool`, `deposit_address` | Lock the Asset rows; read the holder | MySQL |
| – | Pool gauges and low-level alert (metrics scrape, after each assignment) → `deposit_address` | Count slots | MySQL |

## Six questions

| Processing unit | Trigger | Can instances overlap? | Ordering or consistency needed | Partition key | Commit boundary | Retry without repeating the effect; shared state |
|---|---|---|---|---|---|---|
| Reservation (custody-service) | `PUT /internal/v1/exchanges/{exchangeId}/deposit-address` from a creation | Yes: different Exchanges on any instance, and the same Exchange from a replayed creation | One slot per Exchange; one Exchange per slot; no more slots than the capacity per Asset | The Asset's `deposit_address_pool` row, taken with a pessimistic write lock in each short transaction (`DepositAddressRepository.lockPool`, `@Lock(PESSIMISTIC_WRITE)`) | `reserve` commits the assignment, or a reserved slot with `claimed_until` = now + 15 s, before BitGo is asked. `fillIn` commits the address in a second transaction under the same lock (`DepositAddressCommandHandler`) | A repeat for the same Exchange returns its filled slot. One that meets a live claim waits, polling every 100 ms, for up to twice the claim (30 s). A claim that expired is taken over. A failed vendor call releases the reservation (`HeldReservation.close`). An address issued for a slot lost meanwhile is kept as a free slot if the pool has room. Shared state: MySQL |
| Creation request (exchange-service side) | A Guest creation (P1) | Yes | Wait for the address before the Exchange is written | Exchange ID | Nothing is written here until the reservation returns | The custody client reads for 5 s (`application.yml` `openfeign.client.config.custody-service`). A first assignment that calls BitGo can take longer (2 s + 5 s), so the creation fails while custody-service still fills the slot. A replay with the same idempotency key reuses the Exchange ID and finds the slot |
| Cooldown Activity | The Workflow's cooldown timer (`deposit-address-cooldown`, 7 days) | No, per Exchange: one Workflow | Released only once the Exchange is final and no extra deposit keeps the address (ADR-0029) | Exchange ID | `releasedAt` and the command commit together; no result is awaited | `releasedAt` means requested. A rerun publishes the same command, which is safe to repeat |
| Release consumer | `custody.deposit-address-releases.v1`, group `custody-service` | One thread per instance; one instance per partition | Never free an address that another Exchange holds since | Kafka key: Exchange ID | One `READ_COMMITTED` transaction under the pool lock (`DepositAddressCommandHandler.handle`) | Frees only a slot `isHeldBy` that Exchange; otherwise logs and does nothing. 3 attempts, waits 1, 2 s, then `-dlq` for an operator |
| Webhook delivery (from P2) | BitGo webhook | Yes | A deposit is attributed to the holder at that moment | The same pool rows, locked in Asset order | See P2 | See P2 |
| Pool gauges and low-level alert | Metrics scrape; an ERROR log after an assignment that leaves the pool low | Yes, read-only on every instance | None | n/a | n/a: read-only | n/a: nothing to repeat |

## Narrative

The pool is a set of slots per Asset, and one row per Asset in `deposit_address_pool` serialises every change to them. A reservation, a release and a deposit's attribution each take that row lock in a short transaction. None holds it across a call to BitGo.

When no slot is free and the pool has room, custody-service reserves a new slot with a 15 s claim and commits. It then asks BitGo for an address and fills the slot in a second transaction. The claim covers BitGo's 2 s connect and 5 s read, so it ends only when its request died. A second request for the same Exchange that meets the live claim waits, and one that finds it expired takes the slot over (ADR-0022).

Release is the one request with no result (ADR-0029). The Workflow records that it asked, and custody-service frees the slot only if that Exchange still holds it. A release that is dead-lettered leaves the slot assigned, which the low-pool alert shows.

Two gaps leave a slot assigned to nothing. A reservation that outlasts exchange-service's 5 s read timeout completes in custody-service after the creation has failed. A creation that fails after the reservation, for any other reason, does not roll the reservation back. Either way the slot waits for a replay of the same creation, and nothing else frees it.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
