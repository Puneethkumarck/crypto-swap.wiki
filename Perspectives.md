# Perspective reviews

Each review checks one quality across the views that bear on it. A review is an overlay: it links to the view files and annotates them in a table, and it changes no view. crypto-swap v1 is **not deployed and not audited** (README), so most findings are about code, configuration defaults and the ADRs' production target, not about a running system.

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14.

## Index

Counts are of sub-questions, not of annotation rows.

| Perspective | Review question | Met | Missed | Unverified | Top follow-ups |
|---|---|---|---|---|---|
| [Security](Perspectives-Security) | How are Guest funds, credentials and personal data protected, who can reach what, and how is misuse traced? | 0 | 2 | 2 | Add Temporal Cloud credentials to `TemporalConfiguration`. Choose the ingress and private network, and test from outside that only public routes answer. Refine ADR-0026 for the KYC-link audit record, which is written outside its change's transaction |
| [Availability](Perspectives-Availability) | Does each Exchange keep moving, or stop visibly for an operator, through failures and releases, and recover within target? | 0 | 2 | 2 | Decide how a FAILED outbox record is recovered, since an operator retry cannot unblock its key. Add ledger-service's `DlqPartitionFunction` and the `outbox.records` gauge in ledger- and compliance-service. Stop the Notifier sending a notice twice after a crash, or accept it in ADR-0028 |
| [Performance and scalability](Perspectives-Performance-And-Scalability) | Does each time bound hold at today's workload and at a multiple, and what limits growth? | 0 | 2 | 2 | Bound the Deposit Address assignment below exchange-service's 5 s read timeout. Give the Binance client a whole-call deadline, and keep poll runs under `lockAtMostFor`. Get p95 targets and Exchanges per day per Asset; size the pool (at most about 14 per Asset per day at defaults) |
| [Evolution](Perspectives-Evolution) | What would each change the ADRs name require, and has v1 left room for it? | 2 | 0 | 2 | Publish `-api` baselines so japicmp runs (#5). Propose an ADR on event release order. Get the goal and risk limit for a float from the owner |
| [Development resource](Perspectives-Development-Resource) | Who owns each part, who checks a change before it lands, and who runs it live? | 1 | 0 | 3 | Name owners and add `CODEOWNERS` with #5. State operator numbers and on-call. Publish `-api` baselines so japicmp runs |
| [Location](Perspectives-Location) | Where do services run, where are the Guests, and where does Guest data go? | 0 | 0 | 3 | Choose the jurisdiction, then record the hosting and Temporal Cloud region. Add a data-location table to the information view. Write the privacy policy |
| [Cost](Perspectives-Cost) | What would running and maintaining crypto-swap cost, and which assumptions drive it? | 0 | 0 | 4 | Get a budget and the Margin from the owner. Collect vendor prices for a cost-per-Exchange table. Price the topology once hosting is chosen |
| **Total** | | **3** | **6** | **18** | |

## How to read a review

Sub-question IDs carry the perspective's prefix (SEC, AV, PS, EV, DR, LO, CO) so they do not clash with component IDs such as E1 or C1. Each file has the same parts: the review question and scope, two to four sub-questions, the views used, the requirements with who supplied each, an annotation table and conclusions.

**Requirement or characteristic.** A requirement is text from an ADR, an OpenSpec spec, an engineering standard, `docs/agents/harness.md`, an agent skill, or an entry in `docs/agents/learnings.md`. A learnings entry is an agent rule, not a decision, and is marked as such where it is used. A configuration default is a characteristic, not a requirement. The repo states **no SLO, latency target, workload, budget or region**. Where one is missing the requirement reads "none stated", the sub-question is unverified, and the follow-up asks the owner for it.

**Verdicts.**

| Verdict | Means |
|---|---|
| met | The requirement holds, shown by code, a pinned test, a check in the build, or a process the repository runs (a skill step or a hook) |
| missed | Reading the code shows a stated requirement can be broken |
| unverified | It needs a target nobody stated, a measurement, or a deployment that does not exist |

**Roll-up.** Each sub-question lists the requirements it rests on. Its verdict is the worst verdict among the annotation rows that cite those requirements: missed over unverified over met. A sub-question with no row is unverified. Counts are of sub-questions.

ADRs 0017, 0018, 0025 and 0027 each have two halves. The application half is met where a test pins it. The ingress and network half is unverified, because nothing is deployed.

**Source, date cell.** It reads `<source>; <date>; <environment>`. The environments are: *code* (read in the repository at the snapshot), *code default* (a configuration value the deployment may override), *workstation* and *CI* (the build), *sandbox* (the laptop stack), *target* (required by an ADR, not built), and *derived* (arithmetic on the values named). `??` marks a characteristic with no source; its gap is a follow-up.

**Standards.** The engineering standards are Claude artifacts, cited by name and revision. Their local copies are git-ignored and not linked.

**Follow-ups** are typed: *view change* (a view should show something it does not), *ADR proposal* (a decision is needed), or *gap* (work, a measurement or an answer from the owner).

## Findings that cross perspectives

| Finding | Perspectives |
|---|---|
| exchange-service cannot authenticate to Temporal Cloud, which ADR-0005 makes the production runtime | security, availability |
| japicmp is skipped until #5 publishes `-api` baselines | evolution, development resource |
| A FAILED outbox record in four services blocks its Exchange's later results for good, and the operator's retry cannot clear it | availability, development resource |
| The jurisdiction is undecided, and it gates the custody vendor, unclaimed-funds rules, data retention, region and the privacy policy | location, security, cost |
| The Deposit Address pool (100 per Asset, each held about 7 days after an Exchange ends) caps throughput and drives a BitGo cost | performance and scalability, cost |

## View changes proposed

These reviews do not edit the views. They suggest:

- [concurrency/deposit-address-pool.md](Concurrency-Deposit-Address-Pool): record the pool capacity arithmetic.
- [information/README.md](Information): add a data-location table per personal field.
- [deployment/README.md](Deployment) and [deployment/l3-production-target.md](Deployment-L3-Production-Target): list exchange-service as E1 to E19, as the [component map](Context-Component-Map) does (E19 Exchange Jobs). The information view's open question 2 is answered by E19.
- [deployment/l3-local.md](Deployment-L3-Local): route webhooks through nginx and forward only `/v1/guest/`, as its own open questions ask.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
