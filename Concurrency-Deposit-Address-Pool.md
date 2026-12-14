# P7 Deposit Address pool

**Concern:** a Deposit Address has one holder at a time. A reservation may need a new address from BitGo, a vendor call that must not run under a lock, while releases, other reservations and incoming deposits for the same Asset run on other instances.

**Initiators:** P1 (reserve at creation), P3 (release when the cooldown timer fires), P2 (deposit attribution takes the same lock). **Depends on:** BitGo (new addresses).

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
    CRT["Creation request<br/>[Processing unit: HTTP request]<br/>Service Clients, read timeout 5 s"]:::component
    CDA["Cooldown Activity<br/>[Processing unit: Temporal Activity]<br/>Records releasedAt, publishes release"]:::component
    TOUT[("exchange_outbox_record<br/>[Store: table]")]:::store
  end

  KREL[("custody.deposit-address-releases.v1<br/>[Topic]")]:::store
  KRELD[("custody.deposit-address-releases.v1-dlq<br/>[Topic]")]:::store

  subgraph CUC["custody-service [Container: Spring Boot]"]
    RSV["Reservation<br/>[Processing unit: HTTP request]<br/>Internal Custody API, Deposit Address Pool"]:::component
    REL["Release consumer<br/>[Processing unit: Kafka consumer group custody-service]"]:::component
    DEP["Webhook delivery<br/>[Processing unit: HTTP request]<br/>Deposit Tracker, see P2"]:::component
    GAU["Pool gauges and low-level alert<br/>[Processing unit: metrics scrape, after each assignment]"]:::component
    TPOOL[("deposit_address_pool<br/>[Store: table, one row per Asset, pessimistic write lock]")]:::store
    TDA[("deposit_address<br/>[Store: table, claimed_until, optimistic version]")]:::store
  end

  BG["BitGo<br/>[External system]"]:::external
  P1["P1 Guest and operator requests<br/>[Data pipeline]"]:::container

  P1 -- "Create" --> CRT
  CRT -- "PUT deposit-address for Exchange ID [HTTP]" --> RSV
  RSV -- "Lock Asset row" --> TPOOL
  RSV -- "Assign free, claim abandoned, or reserve new slot" --> TDA
  RSV -- "Issue new address, outside the transaction [HTTPS]" --> BG
  RSV -- "Fill in the address" --> TDA
  CDA -- "ReleaseDepositAddressCommand, same transaction" --> TOUT
  TOUT -- "Key: Exchange ID [Kafka]" --> KREL
  KREL -- "Release" --> REL
  REL -- "Lock Asset row" --> TPOOL
  REL -- "Free the slot the Exchange holds" --> TDA
  REL -- "After 3 attempts [Kafka]" --> KRELD
  DEP -- "Lock Asset rows" --> TPOOL
  DEP -- "Read the holder" --> TDA
  GAU -- "Count slots" --> TDA
```

| Shape / style | Meaning |
|---|---|
| Teal rectangle, `[Processing unit: ...]` | Something triggered on its own |
| Green cylinder | Data collection: `[Store: table]` or `[Topic]` |
| Dashed border | External system |
| Blue rectangle | Another pipeline |
| Edge label | The data element, and the transport when it leaves the container |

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
