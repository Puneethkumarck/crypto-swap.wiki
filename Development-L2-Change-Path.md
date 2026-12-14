# Level 2: the change path

**Reader:** coding agents and the maintainer. **Question:** what happens to one change between a `ready-for-agent` issue and a green run on `main`?

Source: `.claude/skills/issue-to-pr/SKILL.md`, `docs/agents/harness.md`, `.github/workflows/check.yml` (all **observed**). The steps are the skill's steps 1 to 8.

**Example.** Issue #216, *Give the website its own design system and restyle the money path*, landed on `main` as one squash commit from pull request #218. It touched the website, `DESIGN.md`, a new ADR-0032, the website spec in `openspec/specs/` and `learnings.md`, and nothing under `ledger-service/` or `custody-service/` (`git show --stat 8c6eaf3a`, **observed**). That is the shape of commit this path produces. Whether that issue ran through every step below is not recorded in the commit.

```mermaid
flowchart TB
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  subgraph LGH["GitHub [Repository and issue tracker]"]
    ISS["Issue labelled ready-for-agent<br/>[Issue]"]:::external
    RUN0["check run of main head<br/>[Pipeline result]"]:::external
    PRQ["Pull request, body starts Closes N<br/>[Pull request]"]:::container
    MAIN["main<br/>[Branch]"]:::container
    HUMAN(["Relabelled ready-for-human<br/>[Hand-off to maintainer]"]):::person
  end

  subgraph LWT["Agent worktree [Environment: workstation build]"]
    S1A{"1 Pick: did main fail?"}
    S1B["Fix a red main<br/>fix/N-main-red branch, own pull request"]:::component
    S1C["next-issue.sh, assign issue,<br/>branch feat/N-change-name from origin/main"]:::component
    S2["2 Propose: openspec-propose<br/>openspec/changes/name, validate, commit"]:::component
    S2D{"Does an ADR settle it?"}
    S3["3 Apply: openspec-apply-change<br/>test-first, make fast, commit, push"]:::component
    S4["4 Review: two fresh agents<br/>spec review and code review, one round"]:::component
    S4F["Fix findings, make fast, commit<br/>comment Review round done"]:::component
    S5["5 Learnings: docs/agents/learnings.md"]:::component
    S6["6 Archive: openspec-archive-change<br/>specs updated, change folder removed"]:::component
    S7["7 Gate: make check in the background<br/>writes sha and exit code to the gate file"]:::component
    S8A{"8 Gate file reads head sha and 0?"}
    S8B{"Has origin/main moved?"}
    S8C{"Touches ledger-service, custody-service<br/>or sends funds out?"}
    S8D["gh pr merge --squash --match-head-commit"]:::component
  end

  subgraph LCI["GitHub Actions [Environment: CI]"]
    CI1["check.yml on push to main<br/>make check, no secrets"]:::infra
  end

  ISS --> S1A
  RUN0 -- "Result read first" --> S1A
  S1A -- "yes" --> S1B
  S1A -- "no, or still running" --> S1C
  S1C --> S2
  S2 --> S2D
  S2D -- "no" --> HUMAN
  S2D -- "yes" --> S3
  S3 --> S4
  S4 --> S4F
  S4F --> S5
  S5 --> S6
  S6 --> S7
  S7 -- "While it runs: gh pr create, illustrated summary" --> PRQ
  S7 --> S8A
  S8A -- "no: fix, push, rerun" --> S7
  S8A -- "yes" --> S8B
  S8B -- "yes: merge origin/main, rerun gate" --> S7
  S8B -- "no" --> S8C
  S8C -- "yes: comment, hold" --> HUMAN
  S8C -- "no" --> S8D
  S8D --> MAIN
  MAIN -- "push" --> CI1
  CI1 -- "Result read by the next run" --> RUN0
```

| Shape / style | Meaning |
|---|---|
| Lane (subgraph) | Where the step happens: GitHub, the agent's worktree, or GitHub Actions |
| Teal rectangle | A pipeline step the agent runs |
| Diamond | A decision in the skill |
| Blue | Branch or pull request |
| Dashed border, grey | A GitHub object the agent reads |
| Stadium, grey | Hand-off to the maintainer |
| Amber | The CI pipeline |

The metamodel has no style for steps; this view reuses `component` for them.

## Narrative

1. **Pick.** The run first reads the CI result of `main`'s head commit. A failed run means this run fixes `main` in its own pull request and picks nothing else. A run still in progress is not waited for. Otherwise `next-issue.sh` names the next eligible issue. The agent assigns it to itself and creates `feat/<n>-<change-name>` from `origin/main`. The branch exists before any proposal.
2. **Propose.** The agent reads the issue, `CONTEXT.md`, `learnings.md`, the ADRs and the standards, then runs `openspec-propose`. That writes a change folder, `openspec/changes/<change-name>`, with a proposal, a design, delta specs and `tasks.md`. `openspec validate` must pass and every acceptance criterion must have a scenario. When no ADR settles a decision, the agent hands the issue to the maintainer: architecture is the maintainer's to decide.
3. **Apply.** `openspec-apply-change` works through `tasks.md`, each task test-first. The agent runs the narrowest test while it works and `make fast` once at the end. The Stop hook also runs `make fast` before any agent turn ends.
4. **Review.** Two fresh agents read `git diff origin/main...HEAD`. One checks the diff against the change's specs, the other against the ADRs and standards. There is one round. Each finding is fixed or recorded as wrong.
5. **Learnings.** Anything that cost a failed check or a wrong turn goes into `docs/agents/learnings.md`.
6. **Archive.** `openspec-archive-change` merges the delta specs into `openspec/specs/` and removes the change folder. The archive copy is gitignored.
7. **Gate.** `make check` runs once per issue, on the branch's last commit, in the background. It writes `<sha> <exit code>` to a gate file under the git common directory. While it runs the agent opens the pull request and posts the illustrated summary.
8. **Merge.** The gate file must name the head commit with exit code 0. If `main` has moved, the agent merges it in and runs the gate again, so the tree that merges is the tree that passed. A change under `ledger-service/` or `custody-service/`, or one that sends funds out, stays open for the maintainer. Anything else is squash-merged.

After the merge, `check.yml` runs `make check` on `main` on a GitHub-hosted runner. Nobody waits for it. The next run reads it in step 1.

## What this path does not have

| Gap | Effect | Status |
|---|---|---|
| No CI on pull requests | A branch whose author skipped the gate can merge; GitHub cannot require a check that never runs | **observed** (`check.yml`) |
| No branch protection or CODEOWNERS | The human hold for ledger, custody and payout code is a rule in the skill, not in GitHub | **observed**; arrives with #5 (`harness.md`) |
| No deploy step after `main` | A green `main` reaches no environment | **observed** |

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
