# Functional view

**Question:** what must crypto-swap do, for whom, and what data passes between its processes?

**Audience:** product and business stakeholders, and anyone new to the project. The notation is sticky notes, simple enough for them to edit.

**State:** current, read from the system on 2026-12-14 (discovery of an existing system). Sources: [README.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/README.md), [CONTEXT.md](https://github.com/Puneethkumarck/crypto-swap/blob/main/CONTEXT.md), the 55 capability specs in [openspec/specs](https://github.com/Puneethkumarck/crypto-swap/tree/main/openspec/specs), the ADRs in [docs/adr](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/adr).

## Files

| File | Content |
|---|---|
| [domain.md](Functional-Domain) | Personas, processes, outcomes and the rules that change the flow |
| [get-an-estimate.md](Functional-Get-An-Estimate) | P1 Get an Estimate |
| [create-an-exchange.md](Functional-Create-An-Exchange) | P2 Create an Exchange |
| [execute-an-exchange.md](Functional-Execute-An-Exchange) | P3 Execute an Exchange (deposit, screen, re-check or approval, sweep, convert, payout), two parts |
| [refund-a-deposit.md](Functional-Refund-A-Deposit) | P4 Refund a deposit |
| [handle-irregular-deposits.md](Functional-Handle-Irregular-Deposits) | P5 Handle late, Extra, Cooldown and Unassigned deposits, two parts |
| [notify-the-guest.md](Functional-Notify-The-Guest) | P6 Notify the Guest |
| [operate.md](Functional-Operate) | P7 Operate (review, recovery, write-off, creation pause), two parts |

## Process map

```mermaid
flowchart LR
  classDef actor fill:#fff,stroke:#333,stroke-width:2px
  classDef auto fill:#bfdbfe,stroke:#1e40af
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4

  P1["P1 Get an Estimate<br/>[Process]<br/>Guest learns what they will probably receive"]:::auto
  P2["P2 Create an Exchange<br/>[Process]<br/>Deposit Address and private link"]:::auto
  P3["P3 Execute an Exchange<br/>[Process]<br/>Deposit to payout"]:::auto
  P4["P4 Refund a deposit<br/>[Process]<br/>Deposit back to the Refund Address"]:::auto
  P5["P5 Handle late, Extra, Cooldown and Unassigned deposits<br/>[Process]<br/>Coins the Exchange did not expect"]:::auto
  P6["P6 Notify the Guest<br/>[Process]<br/>Email notices with action tokens"]:::auto
  P7["P7 Operate<br/>[Process]<br/>Operator settles what the system cannot"]:::auto
  W["Guest wallet and blockchain networks<br/>[External process]<br/>Sends and receives coins"]:::external

  P1 -- "Estimate" --> P2
  P2 -- "Exchange ID, Deposit Address, deadline" --> P3
  W -- "Deposit coins" --> P3
  P3 -- "Payout coins" --> W
  P3 -- "Refund reason" --> P4
  P4 -- "Refund coins" --> W
  P3 -- "Deposit not taken by the Exchange" --> P5
  P5 -- "Late deposit" --> P3
  P5 -- "Returned or refunded coins" --> W
  P3 -- "Status change" --> P6
  P4 -- "Status change" --> P6
  P5 -- "Status change" --> P6
  P6 -- "Action token: approval" --> P3
  P6 -- "Action token: Refund Address" --> P4
  P6 -- "Action token: Cooldown deposit's Refund Address" --> P5
  P3 -- "Held review, stopped step, shortfall Write-off" --> P7
  P7 -- "Release decision, retry or return order" --> P3
  P4 -- "Stopped refund" --> P7
  P7 -- "Refund decision, Refund Address" --> P4
  P5 -- "Deposit to return or close, held Cooldown deposit, late Refund Address, pending Write-off" --> P7
  P7 -- "Return, close, review decision, released address" --> P5
  P7 -- "Creation pause" --> P2
  P7 -- "Action link reissue" --> P6
```

| Shape / style | Meaning |
|---|---|
| Rectangle, blue | Process inside crypto-swap, with its own diagram |
| Rectangle, grey, dashed border | Process outside crypto-swap (external) |
| Solid arrow | Data handed from one process to another, labelled with the data |

## Narrative

A Guest gets an **Estimate** (P1) and creates an Exchange with it (P2), receiving a Deposit Address and a private link. Their coins arrive from their own wallet and P3 carries the deposit through confirmation, Posting, screening and the re-check, then sweeps it to the Venue, converts it and pays it out. When the Exchange cannot complete before the sweep, P3 hands a refund reason to P4. Coins P3 does not take as the Exchange's deposit go to P5, which sends a late deposit back to P3. Every Status change from P3, P4 or P5 reaches P6, which emails a Guest with an email, and puts an action token in the notices that need an answer. Whatever stops or needs a person goes to the Operator in P7, whose decisions flow back to the process that stopped. The Operator also pauses creation in P2 and has action links reissued through P6.

## Connection points

Each map edge appears as a connection point in both processes it joins. Edges to the external process are drawn inside the process diagrams as the Guest's own actions ("Send coins", "Receive the coins").

| Map edge | Out of (connection point) | Into (connection point) |
|---|---|---|
| Estimate | P1 "To P2" | P2 "From P1" |
| Exchange ID, Deposit Address, deadline | P2 "To P3" | P3 part A "From P2" |
| Refund reason | P3 part A "To P4" | P4 "From P3" |
| Deposit not taken by the Exchange | P3 part A "To P5" | P5 part A "From P3" |
| Late deposit | P5 part A "To P3" | P3 part A "From P5" |
| Status change (P3) | P3 part B "To P6" | P6 "From P3, P4 and P5" |
| Status change (P4) | P4 "To P6" | P6 "From P3, P4 and P5" |
| Status change (P5) | P5 part B "To P6" | P6 "From P3, P4 and P5" |
| Action token: approval | P6 "To P3" | P3 part A "From P6" |
| Action token: Refund Address | P6 "To P4" | P4 "From P6" |
| Action token: Cooldown deposit's Refund Address | P6 "To P5" | P5 part B "From P6" |
| Held review, stopped step, shortfall Write-off | P3 part A and B "To P7" | P7 part A "From P3", part B "From P3" |
| Release decision, retry or return order | P7 part A "To P3" | P3 part A and B "From P7" |
| Stopped refund | P4 "To P7" | P7 part A "From P4" |
| Refund decision, Refund Address | P7 part A "To P4" | P4 "From P7" |
| Deposit to return or close, held Cooldown deposit, late Refund Address, pending Write-off | P5 part A and B "To P7" | P7 part B "From P5" |
| Return, close, review decision, released address | P7 part B "To P5" | P5 part A and B "From P7" |
| Creation pause | P7 part B "To P2" | P2 "From P7" |
| Action link reissue | P7 part A "To P6" | P6 "From P7" |

## Trace

Each persona and each process to its entry in [domain.md](Functional-Domain).

| Item | In view | Traced to | In view | Status |
|---|---|---|---|---|
| Guest | all process diagrams | Persona "Guest" | domain.md | matched |
| Delegate | P2, P6 (planned flows) | Persona "Delegate" (planned) | domain.md | matched |
| Operator | P7 | Persona "Operator" | domain.md | matched |
| Sender | P5 part A | Paragraph on the unknown Sender under Personas | domain.md | matched |
| P1 Get an Estimate | get-an-estimate.md | Process P1 | domain.md | matched |
| P2 Create an Exchange | create-an-exchange.md | Process P2 | domain.md | matched |
| P3 Execute an Exchange | execute-an-exchange.md | Process P3 | domain.md | matched |
| P4 Refund a deposit | refund-a-deposit.md | Process P4 | domain.md | matched |
| P5 Handle late, Extra, Cooldown and Unassigned deposits | handle-irregular-deposits.md | Process P5 | domain.md | matched |
| P6 Notify the Guest | notify-the-guest.md | Process P6 | domain.md | matched |
| P7 Operate | operate.md | Process P7 | domain.md | matched |
| Guest wallet and blockchain networks | process map | External systems paragraph | domain.md | matched |
| Operator's client | P7 elements table | none: no Ops Console screen in the repository | domain.md "Assumed" | open |

The trace from each action and data element of this view to the component that performs or carries it is in the context view: [../context/README.md](Context). The trace from each data element to the table, column or derived value that holds it is in the information view: [../information/README.md](Information#trace).

## Open questions

Confirm with product managers:

1. **Operator's client.** Operators reach only the `/ops/v1/**` API. Is there a console screen outside this repository, or do they use an HTTP tool? (assumed: an HTTP client of their choice)
2. **Delegate flows.** ADR-0006 decides the Delegate but no spec builds it. Are a Minimum Receive at creation and Status webhooks the whole of its flow? (planned)
3. **Sender of an Unassigned deposit.** The Operator gives the return destination; how does the Operator learn it from the sender? The specs say only that the Operator gives it. (assumed: through support)
4. **Sticky-note styles.** `metamodel.md` has no entry for the sticky-note classes (`actor`, `manual`, `auto`, `data`, `constraint`) or for the connection point, which this view draws as a purple hexagon (`connect`). They should be added to the shared styles.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
