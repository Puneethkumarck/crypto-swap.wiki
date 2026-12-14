# Development resource perspective

**Review question:** who owns each part of crypto-swap, who checks a change before it lands, and is there anyone to run it once it is live?

**Scope:** every module in the repository, the work loop, the merge gate and CI, and the operating roles production would need. crypto-swap v1 is **not deployed**, so there is no on-call and no operator yet beyond the maintainer playing one in the sandbox.

**Snapshot:** branch `docs/architecture-model` at `695c0d17`, 2026-12-14. Legend in [README.md](Perspectives#how-to-read-a-review).

## Sub-questions

| ID | Sub-question | Requirements | Verdict |
|---|---|---|---|
| DR-1 | Does each part have a named owner, and enough people to change it at the pace needed? | R1, R5, R7 | unverified |
| DR-2 | Does a human check every change to the Ledger, custody or a send of funds before it merges? | R2 | met |
| DR-3 | Does every merge pass the gate the harness requires, and does every rule an agent must follow exist as a check? | R3, R4 | unverified |
| DR-4 | Is there staff, with runbooks, to operate production: operators, on-call, incident response? | R6 | unverified |

## Views used

| View | File | Why |
|---|---|---|
| Development | [README.md](Development), [l2-change-path.md](Development-L2-Change-Path), [l3-quality-gates.md](Development-L3-Quality-Gates), [modules.md](Development-Modules) | Who changes what, and the gates |
| Context L2 | [l2-containers.md](Context-L2-Containers), [component-map.md](Context-Component-Map) | The parts to own |
| Deployment L2 | [README.md](Deployment) | Environments and who runs them |
| Operational | [README.md](Operational) | The operator use cases UC-15 to UC-20 |

## Requirements

| ID | Requirement | Supplied by |
|---|---|---|
| R1 | A named owner per service, and a minimum number of people who can change each | none stated |
| R2 | A pull request stays open for a human when it touches `ledger-service/` or `custody-service/`, or sends funds out | `.claude/skills/issue-to-pr/SKILL.md` step 8.3 |
| R3 | `make check` passes before a merge; `make fast` before an agent ends its turn; a red `main` is fixed first | `AGENTS.md`, `docs/agents/harness.md` |
| R4 | Every rule an agent must follow is also a check in the build | [ADR-0010](https://github.com/Puneethkumarck/crypto-swap/blob/main/docs/adr/0010-engineering-standards-govern-the-stack.md) |
| R5 | Branch protection and CODEOWNERS approval for ledger-service, custody-service and payout code | `harness.md`: planned with #5, not yet a requirement in force |
| R6 | Number of operators, on-call cover, and runbooks for stopped Exchanges and FAILED outbox records | none stated. ADR-0025 says only "a handful of operators" |
| R7 | How long the merge gate may take | none stated. `make fast` has a target of under a minute (`harness.md`); `make check` has none |

## Annotations

| View | Element or relationship | Characteristic | Source, date | Requirement | Verdict |
|---|---|---|---|---|---|
| [development](Development) | Maintainer | One human author on every branch: one email, two spellings of one name, first commit 2026-11-29; triages, decides ADRs, merges held pull requests | `git shortlog`; 2026-12-14; repository | R1 | unverified |
| [development](Development) | Coding agent, review agents | Most changes come from `/issue-to-pr`; two fresh review agents read each diff once | Development view; 2026-12-14; workstation | R1 | unverified |
| [development](Development) | All modules | No `CODEOWNERS` file; `.github` holds only `workflows` | Repository; 2026-12-14; repository | R1, R5 | unverified |
| [l2-change-path](Development-L2-Change-Path) | Pull request to `main` for C1 to C8, L1 to L4, and sends in V3, V4 | Held for the maintainer by path or by the agent's judgement of "sends funds" | SKILL.md step 8.3; 2026-12-14; workstation | R2 | met |
| [l3-quality-gates](Development-L3-Quality-Gates) | Merge gate `make check` | Run on the author's machine; a gate file `<sha> <exit code>` under the git common directory | Development view; 2026-12-14; workstation | R3 | met |
| [l3-ci](Deployment-L3-CI) | CI `check.yml` | On push to `main` only; no run for a pull request, so GitHub cannot require it; no one waits on it | `.github/workflows/check.yml`; 2026-12-14; CI | R3, R5 | met |
| [l3-quality-gates](Development-L3-Quality-Gates) | Checks in `make fast` and `make check` | Spotless, Checkstyle, Error Prone with NullAway, ArchUnit, replay test, JaCoCo 80% line and 70% branch, PIT 70% on `domain..`, OpenAPI drift, version pins | `harness.md`; 2026-12-14; workstation, CI | R4 | met |
| [l3-quality-gates](Development-L3-Quality-Gates) | japicmp | Skipped until #5 publishes a baseline | `harness.md`; 2026-12-14; workstation, CI | R4 | unverified |
| [development](Development) | Engineering standards | Claude artifacts outside the repository; a git-ignored copy in the main checkout only | ADR-0010, `harness.md`; 2026-12-14; workstation | R4 | met |
| [l3-quality-gates](Development-L3-Quality-Gates) | Time of `make check` | How long a full gate takes, and so how many issues one day can merge | `??` | R7 | unverified |
| [operational](Operational) | Operator use cases UC-15 to UC-20 | Ops Console API only, no screens; operators reach it by curl with a key | Operational view, ADR-0025; 2026-12-14; code | R6 | unverified |
| [concurrency](Concurrency) | FAILED outbox record recovery | No runbook or tool | Concurrency open question; 2026-12-14; code | R6 | unverified |

## Conclusions

**DR-1, ownership: unverified.** One person owns everything, helped by coding agents. No rule says how many people must be able to change a service, and there is no `CODEOWNERS`. If the maintainer is away, nothing held for a human can merge, by design.
- Follow-up (gap): the owner states who owns each service and the Ops Console. Add `CODEOWNERS` with #5 as `harness.md` plans.

**DR-2, human check on money code: met.** Changes under `ledger-service/` and `custody-service/` always wait for the maintainer. A send of funds in venue-service or exchange-service waits too, but that rests on the agent's judgement, not on a path rule.

**DR-3, gates: unverified.** The gate runs before each merge, and the build checks most rules from the standards and ADRs. But ADR-0010's binary-compatibility check, japicmp, is skipped until a baseline is published, so one rule is not a running check. The gate's result also lives on one machine, which GitHub cannot see.
- Follow-up (gap): publish the `-api` baselines (#5) so japicmp runs.
- Follow-up (gap): run `check.yml` on pull requests and require it through branch protection (development open question 1).

**DR-4, operating production: unverified.** The Ops Console has routes for every operator use case, but no one is named to use them, there are no screens, no on-call and no runbook for the stops the [availability review](Perspectives-Availability) finds.
- Follow-up (gap): the owner states how many operators v1 needs and their hours, and who answers an alert.
- Follow-up (gap): write runbooks for a stopped Exchange (UC-18), a held review (UC-17) and a FAILED outbox record.

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
