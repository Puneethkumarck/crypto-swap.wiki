# Metamodel

The element types the views of crypto-swap use, and how they relate. Every view draws only these types, and an element keeps the same name, type and style in every view. Domain words follow [CONTEXT.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/CONTEXT.md): write Guest, not user; Estimate, not quote; Venue Order, not order.

## Shared styles

All diagrams paste these `classDef` lines. Colour is always backed by a second cue: the `[Type]` line in the card, the box shape or a dashed border.

| Class | Fill / border | Used for | Second cue |
|---|---|---|---|
| `person` | grey, solid | Persona | Stadium shape, `[Persona]` |
| `external` | darker grey, dashed | External system | Dashed border, `[External system]` |
| `container` | blue | Container | `[Container: technology]` |
| `component` | teal | Component | `[Component: technology]` |
| `store` | green | Database or topic | Cylinder shape, `[Store]` or `[Topic]` |
| `infra` | amber | Platform runtime (Kafka, Temporal, ingress) | `[Container: platform]` |

```
classDef person fill:#e5e7eb,stroke:#374151
classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
classDef container fill:#bfdbfe,stroke:#1e3a8a
classDef component fill:#ccfbf1,stroke:#115e59
classDef store fill:#bbf7d0,stroke:#166534
classDef infra fill:#fde68a,stroke:#92400e
```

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

Functional diagrams use the sticky-note classes from the skill's notation, plus a connection point:

```
classDef actor fill:#fff,stroke:#333,stroke-width:2px
classDef manual fill:#fde68a,stroke:#92400e
classDef auto fill:#bfdbfe,stroke:#1e40af
classDef data fill:#bbf7d0,stroke:#166534
classDef constraint fill:#fecaca,stroke:#991b1b,stroke-dasharray:4
classDef connect fill:#e9d5ff,stroke:#6b21a8
```

| Class | Shape | Meaning |
|---|---|---|
| `actor` | Stadium | Persona |
| `manual` | Rectangle, yellow | User action |
| `auto` | Rectangle, blue | System action |
| `data` | Parallelogram, green | Data element |
| `constraint` | Dashed red | Constraint |
| `connect` | Hexagon, purple | Connection point to another process |

Personas in the model: **Guest**, **Delegate** (planned, ADR-0006), **Operator**, and **Sender**, the unknown sender of an Unassigned deposit, who is not a Guest of any Exchange.

## Context viewpoint

| Type | Meaning | Example |
|---|---|---|
| Software system | crypto-swap as a whole | crypto-swap |
| External system | A separate party that exchanges data with crypto-swap | BitGo, Binance, Didit, Postmark, blockchain networks |
| Container | A deployable runtime or a store owned by one service | exchange-service, Kafka, exchange_service database |
| Component | A module inside a container with one responsibility | Exchange Workflow, Deposit Address Pool |
| Data flow | An arrow in the direction data moves, labelled with the data | `Deposit notification` |

| Browser storage | Data kept only in the Guest's browser, drawn as a `store` | The action secret in local storage (ADR-0009) |

Relationship between levels: *contains*. Arrow direction: at levels 1 and 3 an arrow points the way the data moves, so a read is drawn from the service that answers. At level 2 a synchronous `[HTTP /internal]` arrow is drawn from the caller and its label names what comes back. Transport on a flow: `HTTP` (synchronous; `/v1/guest`, `/ops/v1`, `/internal/v1` or a vendor API), `Kafka` (asynchronous, through the publisher's outbox) or `Temporal` (Workflow start, signal or Activity).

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
| Message (sequence diagram) | A call, event or signal between lanes, labelled with the data and its transport |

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
| Accesses | An arrow from the element that opens the connection to its target |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
