# Development viewpoint

**Question:** where is crypto-swap changed, who changes it, how does a change get checked, and which environments does it reach?

**Audience:** maintainers, coding agents and anyone who reviews or runs the build. Level 1 is for technical leads; levels 2 and 3 are for whoever works an issue.

Each fact is tagged **observed** (read in the file named) or **assumed** (inferred, not written anywhere). crypto-swap v1 is **not deployed** (README). There is no production environment and no delivery process that reaches one.

| File | Level | Shows |
|---|---|---|
| [README.md](Development) | 1 | Topology: people, the one repository, delivery processes, environments; trace table |
| [l2-change-path.md](Development-L2-Change-Path) | 2 | One change from a `ready-for-agent` issue to a merged pull request and the CI run on `main` |
| [l3-quality-gates.md](Development-L3-Quality-Gates) | 3 | The steps of `make fast` and `make check`, and what each one catches |
| [modules.md](Development-Modules) | 3 | The Gradle composite build, module dependencies, and the hexagonal layer rule |

## Level 1: topology

![Development topology as a board: lanes maintainer, coding agent, review agents, GitHub, delivery processes, environments; numbered steps from labelling an issue to CI on main, then the sandbox start; deploy and production not built](img/dev_readme.svg)

| Notation | Meaning |
|---|---|
| Row | A lane: an employee or agent (persona), GitHub, the delivery processes, or the environments |
| Numbered card | A step; read the numbers in order. Step 9, the sandbox start, does not follow from 1 to 8: the maintainer runs it from any working tree |
| Card without a number | What a numbered step in the same column acts on: an issue tracker, a branch, a pull request, a delivery process or an environment |
| Label on a card | Kind of delivery process: agent skill, merge gate (local, before merge), CI (GitHub Actions), manual |
| Yellow | Persona: the maintainer (employee; triages issues, decides architecture, merges held pull requests), the coding agent (Claude Code, one issue per run), the review agents (fresh per issue; spec review and code review) |
| Grey on the GitHub row | A tool supplied by someone else: GitHub Issues |
| Blue | A branch or a pull request in the one repository |
| Teal | A delivery process |
| Amber | An environment |
| Grey card labelled `NOT BUILT` | A process or environment that does not exist: what a production delivery would need |

The metamodel has no notation for repositories, delivery processes or environments, so this view gives each its own lane.

### Narrative

There is one repository, a monorepo (ADR-0008, **observed**). It holds five backend services, the website, the shared ArchUnit rules, the OpenSpec specs, the ADRs and the agent harness. A change to a contract and to its consumers lands in one commit, because the root composite build compiles them together (ADR-0010, **observed** in `settings.gradle`).

Most changes are made by a **coding agent** running `/issue-to-pr` (`.claude/skills/issue-to-pr/SKILL.md`, **observed**). The **maintainer** writes and labels issues, answers hand-offs, and merges the pull requests the agent must not merge: ledger-service, custody-service, or anything that sends funds out (**observed**, step 8). Two **review agents** read each diff once, with no account of it from the author.

The **merge gate** is `make check` on the machine that did the work. No CI run starts for a pull request (**observed**, `.github/workflows/check.yml` triggers on `push` to `main` only). CI then runs the same `make check` on `main` after the merge. Nobody waits for that result; the next `/issue-to-pr` run reads it first and fixes a red `main` before any other work.

The **local sandbox** is started by hand with `local/sandbox.sh up`. It builds the service jars from the working tree, not from `main` or from a published artifact (**observed**).

No process deploys anything. There is no Dockerfile, no published artifact and no deploy workflow (**observed**: none found). Production exists only as decisions in ADRs; see [../deployment/l3-production-target.md](Deployment-L3-Production-Target).

### Environments

| Environment | Purpose | Target of | Status |
|---|---|---|---|
| Workstation build | `make fmt`, `make fast`, `make check` while a change is made, and the merge gate | Work loop, merge gate, the `make fast` Stop hook | **observed** |
| Local sandbox | Run the whole system by hand against vendor test environments, record evidence per test case | `local/sandbox.sh up` | **observed** (#220) |
| CI | Confirm `make check` on each push to `main`; fill the build cache for the next run | `check.yml` | **observed** |
| Production | Serve Guests | Nothing | **not built**; decided in ADR-0005, 0012, 0015, 0017, 0018, 0023, 0025, 0027 |

### Release order

The monorepo makes most ordering a compile-time matter. What still has an order:

| Must come first | Before | Why | How it is held today |
|---|---|---|---|
| A `-api` contract change | Its consumers | Consumers compile against it | One commit; the composite build compiles both (**observed**) |
| exchange-service's OpenAPI document (`exchange-service/openapi/guest-api.json`) | The website's generated client | The website calls only through that client (ADR-0010) | Same commit; `OpenApiDriftIntegrationTest` and `generated-client-drift.test.ts` fail on a mismatch (**observed**) |
| A Flyway migration | The code that reads the new column | Each service owns its schema | Same jar (**observed**) |
| An Exchange Workflow change that replays its recorded histories | Any deploy that keeps Exchanges in flight | ADR-0030 | `ExchangeWorkflowReplayTest` in `fast` (**observed**) |
| A consumer that tolerates a new event field | The publisher that sends it | Services would deploy separately | **Not held.** Only matters once services deploy apart (**assumed**) |
| A published `-api` baseline | japicmp | The comparison needs a baseline | **Not held.** Every `*ApiBaselineVersion` in `gradle.properties` is empty, so japicmp is skipped (#5) |

### How artifacts are versioned

| Artifact | Version | Status |
|---|---|---|
| Service jars (`bootJar`) | `0.1.0-SNAPSHOT` in each service's `build.gradle`; build info without the time | **observed**. The git commit is the only real version |
| `-api` and `-client` jars | Same; `publish-lib.gradle` publishes to `build/repo` unless `MAVEN_REPOSITORY_URL` is set | **observed**. Nothing is published yet (#5) |
| Website | No version; `next build` output in `website/.next` | **observed** |
| Specs | `openspec/specs/` on `main`; a change folder lives only on its branch, and the archive is gitignored | **observed** |
| Every library and tool | Pinned in the root `gradle.properties`; the website's in `package.json` and its lockfile | **observed** |
| Sandbox images | `bitgo/express:latest`, `nginx:1.29-alpine`, `python:3.13-slim` in `local/compose.yaml`, not pinned in `gradle.properties` | **observed** |

## Trace

Every context component maps to one repository module. Paths are relative to the repository root.

| Components | Code or tool-authored | Repository module | Changed by | Runs in |
|---|---|---|---|---|
| W1 Exchange Form, W2 Status Page, W3 Tracker, W4 Information Pages | Code | `website/src/{exchange,exchange-status,tracker,site,app}` | Coding agent, maintainer | Local sandbox (`next dev`); CI and workstation (Vitest, `next build`) |
| W5 Guest API Client | Generated code | `website/src/api/generated/`, from `exchange-service/openapi/guest-api.json` | `npm run generate:api` | As W1 |
| E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, E13, E14, E15, E16, E17, E18, E19 | Code | `exchange-service/exchange-service` (contracts in `exchange-service-api`, client in `exchange-service-client`) | Coding agent, maintainer | Local sandbox (host JVM); CI and workstation (test JVM) |
| C1, C2, C3, C4, C5, C6, C7, C8 | Code | `custody-service/custody-service` (+ `-api`, `-client`) | Coding agent; merge held for the maintainer | As exchange-service |
| V1, V2, V3, V4, V5, V6 | Code | `venue-service/venue-service` (+ `-api`, `-client`) | Coding agent; merge held when it sends funds | As exchange-service |
| L1, L2, L3, L4 | Code | `ledger-service/ledger-service` (+ `-api`, `-client`) | Coding agent; merge held for the maintainer | As exchange-service |
| O1, O2, O3, O4, O5, O6 | Code | `compliance-service/compliance-service` (+ `-api`, `-client`) | Coding agent, maintainer | As exchange-service |
| exchange_service, custody_service, venue_service, ledger_service, compliance_service databases | Code (schema) | Each service's `src/main/resources/db/migration` (Flyway); local users in `local/mysql/01-databases.sh` | With the service | Local sandbox (one MySQL); CI (a container per suite) |
| Kafka topics and bindings | Configuration | Topic names and bindings in each service's `application.yml`; event schemas in the `-api` modules | With the service | Local sandbox; CI |
| Temporal Workflow types, task queue `exchange-workflow` | Code and configuration | `exchange-service/exchange-service/.../infrastructure/workflow`, histories in `src/test/resources/*workflow-histories` | With exchange-service | Local sandbox; CI |
| Ingress | Configuration | `local/proxy/nginx.conf` for the sandbox only. No production ingress is in the repository | Maintainer | Local sandbox |
| Shared ArchUnit rules | Code (test fixture) | `platform/architecture-rules` | Coding agent, maintainer | Workstation, CI |
| Build and checks | Code | `build.gradle`, `settings.gradle`, `gradle.properties`, `config/`, `bin/`, `Makefile`, `.github/workflows/check.yml` | Coding agent, maintainer | Workstation, CI |
| Agent harness | Configuration | `.claude/settings.json`, `.claude/hooks/`, `.claude/skills/`, `docs/agents/` | Maintainer | Workstation |
| Specs and decisions | Documents | `openspec/specs/`, `docs/adr/`, `CONTEXT.md`, `DESIGN.md` | Coding agent (specs), maintainer (ADRs) | None |

**Excluded**, with the reason:

| Element | Why it is not developed here |
|---|---|
| Guest, Operator, Delegate | Personas |
| BitGo, Binance, Didit, Postmark, blockchain networks | External systems. Only their stand-ins are in the repository: WireMock stubs in test fixtures, `local/binance-stub/stub.py` |
| BitGo Express | Supplied image, used as is (`bitgo/express:latest`) |
| Kafka, Temporal, MySQL engines | Supplied images; only their configuration and version pins are here |
| Engineering standards | Claude artifacts outside the repository (ADR-0010); a git-ignored local copy sits in the main checkout |

## Open questions

1. **No pull request CI.** Merges rest on a local `make check` and a gate file on the author's machine. Should a pull request run `check.yml`, and should branch protection require it? (`harness.md` says branch protection and CODEOWNERS arrive with #5.)
2. **No deploy process.** What builds the deployable artifact (image or jar), where is it stored, and what promotes it? No Dockerfile exists.
3. **No published `-api` baseline.** japicmp is wired but skipped until #5 publishes a version. Until then a breaking contract change is caught only by compiling its consumers in the same build.
4. **Vendor checks in CI.** `harness.md` says vendor sandboxes run only in CI with stored secrets; `check.yml` has no secrets and `local/README.md` defers this to #47. Which is the plan?
5. **Release order between services.** Once services deploy apart, who checks that a consumer tolerates a new event field before its publisher ships? Nothing does today.
6. **Sandbox images are not pinned** like the test images are (`bitgo/express:latest`). Should they move to `gradle.properties`?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
