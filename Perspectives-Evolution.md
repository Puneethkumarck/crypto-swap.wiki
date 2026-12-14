# Evolution perspective

**Review question:** what would each change the ADRs already name require across the system, and has v1 left room for it?

**Scope:** the changes the ADRs and the development view name as coming, not invented ones:

| Change | Named in |
|---|---|
| Delegates: AI agents acting for a Guest through an API key and an MCP server | [ADR-0006](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0006-delegates-are-an-additional-layer.md) |
| A second custody vendor (Fireblocks) or Venue | [ADR-0004](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0004-custody-vendor-holds-keys.md), [ADR-0008](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0008-monorepo-of-five-hexagonal-services.md) |
| Services deployed apart, with published `-api` versions | [ADR-0010](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0010-engineering-standards-govern-the-stack.md), #5, the development view's release order |
| A prefunded float on the Venue and fixed rates | [ADR-0002](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0002-transfer-deposit-to-venue-per-exchange.md), [ADR-0003](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0003-floating-rates-only-in-v1.md) |

Two smaller ones are noted in the annotations: more operators with roles (ADR-0025) and a new Asset (information view open question 3).

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14. crypto-swap v1 is not deployed, so no change has yet had to keep a running system going. Legend in [README.md](Perspectives#how-to-read-a-review).

## Sub-questions

| ID | Sub-question | Requirements | Verdict |
|---|---|---|---|
| EV-1 | Has v1 left the room ADR-0006 asks for the Delegate layer? | R1 | met |
| EV-2 | Does all custody and Venue access go through our own ports, so a vendor can be replaced? | R2, R3 | met |
| EV-3 | Can a service and its contracts change and ship apart from its consumers once services deploy separately? | R4, R5, R6 | unverified |
| EV-4 | Is the impact of a float and fixed rates known and bounded? | R7 | unverified |

R8 and R9 belong to the two smaller changes and are outside the sub-questions.

## Views used

| View | File | Why |
|---|---|---|
| Context L2 and L3 | [l2-containers.md](Context-L2-Containers), [l3-custody-service.md](Context-L3-Custody-Service), [l3-venue-service.md](Context-L3-Venue-Service), [l3-exchange-service.md](Context-L3-Exchange-Service) | Ports and adapters each change touches |
| Information | [exchange-service.md](Information-Exchange-Service), [events.md](Information-Events) | Columns and event contracts that must change |
| Development | [README.md](Development), [modules.md](Development-Modules) | Release order, japicmp, the layer rule |
| Functional | [execute-an-exchange.md](Functional-Execute-An-Exchange) | The steps a float would remove |

## Requirements

| ID | Requirement | Supplied by |
|---|---|---|
| R1 | v1 leaves room for Delegates: an idempotency key on creation, the website calling the public API, a channel recorded on each Exchange, Status changes published through the outbox | ADR-0006 |
| R2 | All custody access goes through our own Wallet interface so the vendor can be replaced | ADR-0004 |
| R3 | Domain and application code depend on no framework or vendor; an architecture test fails the build otherwise | ADR-0008, Architecture Standards rev 178 |
| R4 | Every `-api` module is checked for binary compatibility against its last published version | ADR-0010 |
| R5 | A consumer tolerates a new event field before its publisher ships it | none stated (development view release order: "Not held") |
| R6 | An incompatible Workflow change takes a version branch once an environment keeps Exchanges in flight | [ADR-0030](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0030-exchange-workflow-changes-replay-recorded-histories.md) |
| R7 | What a float must achieve (speed, fixed rates) and the risk it may carry | none stated. ADR-0002 calls it "the main lever"; ADR-0003 says revisit |
| R8 | If operators need different permissions, each entry gains a role and each route declares the role it needs | [ADR-0025](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0025-operators-are-admitted-by-a-key-from-configuration.md) |
| R9 | How a new Asset is added, and its canonical name | none stated |

## Annotations

| View | Element or relationship | Characteristic | Source, date | Requirement | Verdict |
|---|---|---|---|---|---|
| [information/exchange-service](Information-Exchange-Service) | `exchange.channel`, `exchange.idempotency_key` | Unique together; the key is scoped to the web channel | Information view, ADR-0012; 2026-12-14; code | R1 | met |
| [l2-containers](Context-L2-Containers) | website to E1 through W5 Guest API Client | The website calls only `/v1/guest/**` through the generated client; drift tests on both sides | ADR-0010, development release order; 2026-12-14; code | R1 | met |
| [component-map](Context-Component-Map) | E12 Exchange Outbox, status topic | Status changes go out on `exchange-exchange-status-notifications`; E13 Notifier is already a second consumer | Component map; 2026-12-14; code | R1 | met |
| [component-map](Context-Component-Map) | E6 Creation Guard | Limits key on the IP; a Delegate would need limits keyed on its API key, which does not exist yet | ADR-0006, ADR-0027; 2026-12-14; code | R1 | met |
| [l3-custody-service](Context-L3-Custody-Service) | C6 BitGo Wallet Adapter behind `Wallet` | Port at `custody/domain/wallet/Wallet.java`; the domain names no vendor, but relies on the vendor taking our public ID as an idempotency key (`sequenceId`, ADR-0022), which a second vendor must also offer | Code, ADR-0022; 2026-12-14; code | R2, R3 | met |
| [l3-venue-service](Context-L3-Venue-Service) | V5 Binance Adapter | Behind venue-service ports; withdrawal history look-up is Binance-shaped (ADR-0022) | Context view; 2026-12-14; code | R3 | met |
| [modules](Development-Modules) | `platform/architecture-rules`, `ArchitectureTest` per service | Fails `make fast` on a broken layer direction | Development view; 2026-12-14; workstation, CI | R3 | met |
| [modules](Development-Modules) | japicmp on every `-api` | Wired but skipped: every `*ApiBaselineVersion` in `gradle.properties` is empty, nothing is published (#5) | Development view; 2026-12-14; code | R4 | unverified |
| [development](Development) | Release order between services | One commit compiles a contract and its consumers; no check for a consumer that tolerates a new field | Development view; 2026-12-14; code | R5 | unverified |
| [development](Development) | `ExchangeWorkflowReplayTest` | Replay test in `make fast`; the rule binds at the first kept environment | ADR-0030; 2026-12-14; workstation, CI | R6 | met |
| [information/custody-service](Information-Custody-Service) | New Asset | Needs a pool row by migration; custody-service names it `USDT_ERC20`, the other services `USDT` | Information open questions 3, 5; 2026-12-14; code | R9 | unverified |
| [component-map](Context-Component-Map) | E3 Operator Key Filter | All operators equal; a role per entry can be added without moving a route | ADR-0025; 2026-12-14; code | R8 | met |
| [execute-an-exchange](Functional-Execute-An-Exchange) | Sweep, Venue credit, Venue Order steps of E8 | A float would remove the sweep and the credit wait from the Workflow, add a Venue inventory account to the Ledger (L2) and a rebalancing flow, and bring fixed-rate Estimates to E4 | ADR-0002, ADR-0003; 2026-12-14; design only | R7 | unverified |

## Conclusions

**EV-1, room for Delegates: met.** Each item ADR-0006 lists is in place: the channel and idempotency key on every Exchange, the website on the public API through a generated client, and Status changes on a topic that already has a second consumer. What the layer itself needs (API keys, limits per key, a Minimum Receive in the Workflow) is new work, as ADR-0006 expects.

**EV-2, replacing a vendor: met.** custody-service reaches BitGo only through the `Wallet` port, and every service's layer rule is a build check. A second custody vendor still needs its own webhook receiver, an idempotency key it honours as BitGo honours `sequenceId` (ADR-0022), and a new claim analysis.

**EV-3, shipping apart: unverified.** Today a contract and every consumer compile in one build, so a break cannot merge. Once services deploy apart, two things are missing: a published baseline for japicmp, and a rule that a consumer accepts a new field before its publisher ships. No requirement states the second.
- Follow-up (gap): publish the `-api` baselines (#5) so japicmp runs.
- Follow-up (ADR proposal): a release-order rule for events (tolerant readers first) and how it is checked.

**EV-4, float and fixed rates: unverified.** The ADRs name the change but give it no goal or risk limit. The annotation lists the elements it would touch: the Exchange Workflow, the Estimator, the Ledger and venue-service.
- Follow-up (gap): ask the owner what speed or product goal would justify a float, and the inventory risk allowed, before any design.

**Outside the sub-questions.** More operators with roles is met: ADR-0025 leaves room for a role per entry. Adding an Asset is unverified: it needs a migration, and the Asset's name differs between custody-service and the rest.
- Follow-up (gap): decide the canonical Asset name before a new Asset is added (information open question 5).

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
