# Level 2: the change path

**Reader:** coding agents and the maintainer. **Question:** what happens to one change between a `ready-for-agent` issue and a green run on `main`?

Source: `.claude/skills/issue-to-pr/SKILL.md`, `docs/agents/harness.md`, `.github/workflows/check.yml` (all **observed**). The steps are the skill's steps 1 to 8.

**Example.** Issue #216, *Give the website its own design system and restyle the money path*, landed on `main` as one squash commit from pull request #218. It touched the website, `DESIGN.md`, a new ADR-0032, the website spec in `openspec/specs/` and `learnings.md`, and nothing under `ledger-service/` or `custody-service/` (`git show --stat 8c6eaf3a`, **observed**). That is the shape of commit this path produces. Whether that issue ran through every step below is not recorded in the commit.

![The change path as a board: lanes GitHub, agent worktree, checks, maintainer, GitHub Actions; numbered cards for the skill's steps 1 to 8](img/dev_l2_change_path.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: where the step happens, or who takes it over |
| Column | One step of the skill; the header names it |
| Numbered card | A step the agent runs; the numbers are the skill's steps 1 to 8 |
| Card without a number | What the step in its column reads, writes or does next |
| Red card | A decision in the skill: when its condition holds, the run goes elsewhere (a fix, a rerun of step 7, or the maintainer) |
| Colour | Blue: the agent's work, the branch and the pull request. Grey: a GitHub object the agent reads. Yellow: hand-off to the maintainer. Purple: the CI pipeline |

## Steps and checks

The exact commands and labels behind each card.

| Step | Runs in the agent worktree, or GitHub Actions after the merge | On GitHub | Checks |
|---|---|---|---|
| 1 Pick | `next-issue.sh`, assign the issue, branch `feat/N-change-name` from `origin/main` | Reads the check run of `main`'s head first, then the issue labelled `ready-for-agent` | Did `main` fail? Yes: fix a red `main` on a `fix/N-main-red` branch, in its own pull request. No, or still running: go on |
| 2 Propose | `openspec-propose`: `openspec/changes/<name>`, validate, commit | | Does an ADR settle it? No: relabelled `ready-for-human`, hand-off to the maintainer |
| 3 Apply | `openspec-apply-change`: test-first, `make fast`, commit, push | | |
| 4 Review | Two fresh agents, spec review and code review, one round. Then fix findings, `make fast`, commit, comment "Review round done" | | |
| 5 Learnings | `docs/agents/learnings.md` | | |
| 6 Archive | `openspec-archive-change`: specs updated, change folder removed | | |
| 7 Gate | `make check` in the background; writes sha and exit code to the gate file | While it runs: `gh pr create` and the illustrated summary. The pull request body starts `Closes N` | |
| 8 Merge | `gh pr merge --squash --match-head-commit` | The squash commit lands on `main` | Gate file reads head sha and 0? No: fix, push, rerun 7. Has `origin/main` moved? Yes: merge `origin/main`, rerun 7. Touches ledger-service, custody-service or sends funds out? Yes: comment, hold, relabelled `ready-for-human` |
| After the merge | GitHub Actions: `check.yml` on push to `main`, `make check`, no secrets | The run's result is read by the next run's step 1 | |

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
