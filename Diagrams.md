# Diagrams

Every diagram in `docs/architecture` is an SVG in `../img/`, built from a spec in `specs/` by `svgkit.py`. Diagrams have no arrows between elements: layers, lanes and numbers carry the order and the dependencies, and the tables under each image carry the detail.

```
python3 docs/architecture/diagrams/build.py                 # build every spec
python3 docs/architecture/diagrams/build.py uc02 ctx_l2     # only specs whose name starts with these
python3 docs/architecture/diagrams/build.py --png /tmp/out  # also screenshot each SVG with Chrome, to check it
```

To change a diagram, edit its spec and rebuild; never edit an SVG by hand. Each SVG carries its own styles and a dark-mode palette, because GitHub shows it as an image.

## Spec names

`<prefix>_<file name>[_<n>]`, where `n` counts the diagrams in one Markdown file when it has more than one.

| Prefix | Folder |
|---|---|
| `ctx_` | context |
| `fn_` | functional |
| `info_` | information |
| `ops_` | operational (README) |
| `ucNN_` | operational/sequences |
| `conc_` | concurrency |
| `dev_` | development |
| `dep_` | deployment |
| `persp_` | perspectives |

## Layouts

| Layout | Use for | Reads as |
|---|---|---|
| `Stack` | C4 levels, deployment, development, maps | Numbered layers top to bottom; each layer uses the one below; boxes on a 12-column grid, so a box directly under another is what it uses |
| `Seq` | Use-case sequences | Layer bands left to right; numbered step bars between lanes; frames for branches |
| `Board` | Process flows, pipelines, state maps | Swimlanes as rows; numbered cards left to right in time order |
| `Tables` | ERDs | Entity cards; a foreign key shows the table it points at as a tag in that table's colour |

### Stack

```python
from svgkit import Stack
d = Stack("Title", "One-line reading hint")
d.layer(1, "People", [dict(col=3, span=3, icon="person", name="Guest", tech="[Persona]",
                           desc="Swaps crypto", color="n", chips=["..."], external=False)],
        groups=[("Money movers", 0, 6)], height=92)
d.via("HTTPS", [("one origin", "t")])   # strip between two layers: how the upper reaches the lower
```

Columns run 0 to 11. `height` is the box height (default 92); raise it when a box has a description and chips.

### Seq

```python
from svgkit import Seq
d = Seq("UC-02 · Create an Exchange · part 2", "subtitle")
d.layer("People", "n", ("G", "person", "Guest"))
d.layer("exchange-service", "a", ("GAPI", "api", "Guest API"), ("AGG", "service", "Exchange Aggregate"))
d.step("GAPI", "AGG", "create Exchange")      # call; numbered automatically
d.reply("AGG", "GAPI", "Exchange")            # reply
d.do("GAPI", "bind key to Exchange ID")       # work inside one lane
d.alt("alt", "key already bound"); ...; d.otherwise("pool full"); ...; d.end()   # kind: alt, opt, loop
d.note("8–9 are one MySQL transaction")
```

Layer order, left to right, in every use case: People, website, exchange-service, Platform (Temporal, Kafka), domain services (custody, venue, ledger, compliance), Vendors. Leave out layers a use case does not touch. Keep step text under about 40 characters; move routes, codes and detail to the step table under the image. Keep the step numbers equal to the step table's numbers.

### Board

```python
from svgkit import Board
d = Board("P1 · Get an Estimate", "subtitle", col_headers=None)
d.lane("G", "person", "Guest", "x", "sub-label")
d.card("G", 0, "Open the exchange form", kind="guest")         # numbered
d.card("D", 3, "Margin (configuration)", kind="data", number=False)
d.card("S", 2, "Long step", kind="system", span=2, color="a")
```

Cards in the same lane and column stack. Functional flows use the lanes Guest or Operator (`x`), System (`a`), Data (`b`), Rules (`e`), and a `next` card (`d`) for a connection point to another process.

### Tables

```python
from svgkit import Tables
d = Tables("ledger-service · data", "subtitle", ncols=2)
d.table("POSTING", "c", [("id", "string", "PK"), ("posting_id", "", "→ POSTING")], note="...")
```

Flags: `PK`, `UK`, any other short text, or `→ TABLE` for a foreign key.

## Colours

| Key | Colour | Used for |
|---|---|---|
| `n` | grey | People, vendors, neutral |
| `t` | teal | Ingress, the front door |
| `a` | blue | website, exchange-service, system actions |
| `d` | purple | Platform: Temporal, Kafka; links to other processes |
| `b` | green | custody, venue (money movers); data |
| `c` | amber | ledger, compliance (books and checks) |
| `e` | red | Rules, refusals, failures |
| `x` | yellow | Human actions |

## Icons

`person`, `operator`, `browser`, `gateway`, `service`, `workflow`, `queue`, `database`, `vault`, `swap`, `ledger`, `check`, `mail`, `cloud`, `key`, `exchange`, `eye`, `gear`, `clock`, `outbox`, `inbox`, `api`.

## Legends

Each image is followed by a legend table. Use the one for its layout, adding rows only for what the diagram adds.

**Stack**

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer uses the one below it |
| Box | An element: name, [type: technology], what it does |
| Box directly under another | The lower box is what the upper one uses |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the transport |
| Chips in a box | Parts, routes or topics the element holds |
| Dashed border | Outside the system |
| Colour | Blue: ours, applications. Purple: platform. Green: money movers. Amber: books and checks. Teal: front door. Grey: people and vendors |

**Seq**

| Notation | Meaning |
|---|---|
| Coloured header band | A layer, in the same left-to-right order in every use case |
| Bar with a number | One step, from the numbered end (the caller) to the solid bar end (the callee) |
| Dashed bar | A reply |
| Pill in one lane | Work inside one participant |
| Frame with a tab | `alt`: one branch runs, branches split by a dashed `else` line. `opt`: runs only if the condition holds. `loop`: repeats |
| Note | A fact that holds for the steps around it |

**Board**

| Notation | Meaning |
|---|---|
| Row | A lane: who acts, or what is held |
| Numbered card | A step; read the numbers in order. Cards in one column happen together |
| Card without a number | A fact the step beside it uses: configuration or a rule |
| Label on a card | Kind of step; colour repeats it |

**Tables**

| Notation | Meaning |
|---|---|
| Card | One table; the header names it, the line under it says what a row is |
| Key icon | Primary key (bold) or unique key (`UK`) |
| Coloured `→ TABLE` tag | Foreign key to that table, in that table's colour |
| `?` after a type | Nullable |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
