# Metamodel

The element types the views of crypto-swap use, and how they relate. Every view draws only these types, and an element keeps the same name, type and style in every view. Domain words follow [CONTEXT.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/CONTEXT.md): write Guest, not user; Estimate, not quote; Venue Order, not order.

## Shared styles

Every diagram is an SVG with icons, built from a spec in [diagrams/](Diagrams); the guide there holds the layouts, colours, icons and the standard legends. Diagrams draw no arrows between elements. Order and dependency are carried by position instead:

- **Layers (Stack).** Numbered layers run top to bottom, and each layer uses the one below it. A box directly under another is what that box uses. A strip between two layers names how the upper reaches the lower: the transport and the route.
- **Steps (Seq).** Participants stand in layer bands in a fixed left-to-right order: People, website, exchange-service, Platform, domain services, Vendors. A step is a numbered bar from the caller to the callee; a dashed bar is a reply.
- **Lanes (Board).** Rows are lanes; numbered cards run left to right in time order.
- **Tables.** An entity card per table; a foreign key is a tag in the colour of the table it points at.

Colour is always backed by a second cue: a `[Type]` line, a kind label on the card, an icon, or a dashed border for anything outside the system.

| Colour | Used for |
|---|---|
| Grey | People, vendors and other external systems (dashed border) |
| Teal | Ingress, the front door |
| Blue | website, exchange-service, system actions |
| Purple | Platform: Temporal, Kafka; links to other processes |
| Green | custody-service, venue-service (money movers); data elements |
| Amber | ledger-service, compliance-service (books and checks) |
| Red | Rules, refusals, failures |
| Yellow | Human actions |

## Functional viewpoint

| Type | Meaning | Example |
|---|---|---|
| Persona | A role acting on the system | Guest, Operator |
| Process | A named business process | Execute an Exchange |
| User action | A manual step by a persona | Send coins to the Deposit Address |
| System action | A step the system performs | Screen the deposit |
| Data element | Data one action produces and others consume | Estimate, Deposit Address |
| Constraint | A condition that changes the flow | Drift over 2% against the Guest |
| Connection point | Where a process hands data to, or takes data from, another process | "to Refund a deposit" |

Functional diagrams are Boards: a lane for the persona (yellow cards), the system (blue), data (green) and rules (red). A purple `next` card is a connection point to another process. Configuration and constraints are unnumbered cards beside the step they apply to.

Personas in the model: **Guest**, **Delegate** (planned, ADR-0006), **Operator**, and **Sender**, the unknown sender of an Unassigned deposit, who is not a Guest of any Exchange.

## Context viewpoint

| Type | Meaning | Example |
|---|---|---|
| Software system | crypto-swap as a whole | crypto-swap |
| External system | A separate party that exchanges data with crypto-swap | BitGo, Binance, Didit, Postmark, blockchain networks |
| Container | A deployable runtime or a store owned by one service | exchange-service, Kafka, exchange_service database |
| Component | A module inside a container with one responsibility | Exchange Workflow, Deposit Address Pool |
| Data flow | A dependency between two elements: a box above what it uses, with the transport on the strip between their layers and the data in the table under the diagram | `Deposit notification` |

| Browser storage | Data kept only in the Guest's browser, drawn as a box with the database icon | The action secret in local storage (ADR-0009) |

Relationship between levels: *contains*. At every level the caller sits above what it calls, so the layer order shows who starts an interaction. The numbered table under each diagram names what flows each way. Transport on a flow: `HTTP` (synchronous; `/v1/guest`, `/ops/v1`, `/internal/v1` or a vendor API), `Kafka` (asynchronous, through the publisher's outbox) or `Temporal` (Workflow start, signal or Activity).

## Information viewpoint

| Type | Meaning |
|---|---|
| Model | The operational model of one service's database. crypto-swap has no analytical model in v1. |
| Table | A Flyway-managed MySQL table, owned by exactly one service |
| Attribute, PK, FK | Columns. Foreign keys exist only inside one service's database; across services an ID is a *reference*, not a key. |
| Event | A Kafka message schema from a `-api` module, treated as a table-shaped record in flight |

## Operational viewpoint

| Type | Meaning |
|---|---|
| Lane | One persona, one context component or one external system |
| Activity, decision, data store | Steps inside a lane |
| Step (sequence diagram) | A call, event or signal between lanes, drawn as a numbered bar; its transport and detail are in the step table under the diagram |

## Concurrency viewpoint

| Type | Meaning |
|---|---|
| Data pipeline | An end-to-end path, such as "deposit to payout" |
| Processing unit | Something triggered on its own: a Kafka consumer group, a Workflow, an Activity worker, a scheduled job, an HTTP request |
| Data collection | A table or a topic |

## Development viewpoint

| Type | Meaning |
|---|---|
| Repository, branch, pull request | Where code lives and how it moves |
| Delivery process, pipeline, step | How a change is checked and delivered |
| Environment | A logical place where artifacts run |
| Employee or agent | Who changes code, including coding agents |

## Deployment viewpoint

| Type | Meaning |
|---|---|
| Infrastructure resource | A provider, a container image or a process on a host |
| Environment | From the development viewpoint |
| Accesses | The element that opens the connection sits above its target; the strip between them names the port or protocol |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
