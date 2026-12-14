# Level 3: CI and the workstation gate

**Reader:** whoever maintains the build or investigates a red `main`. **Question:** where do the tests run, what do they start, and what do they reach?

Sources: `.github/workflows/check.yml`, `Makefile`, `bin/check-workers.sh`, `gradle.properties`, each service's `TestcontainersConfiguration` and test fixtures, `docs/agents/harness.md` (all **observed**).

**One shape, two places.** The merge gate (`make check` on the author's laptop or agent worktree) and CI (`make check` on a GitHub-hosted runner) run the same Gradle build with the same containers. This view draws CI; the table after it lists where the gate differs.

![CI as six layers: people, GitHub, the runner's Gradle build, test JVMs, Testcontainers on the runner's Docker, registries](img/dep_l3_ci.svg)

| Notation | Meaning |
|---|---|
| Numbered band | One layer. Read top to bottom: each layer opens connections to the one below it |
| Box | An element: name, [type: technology], what it holds or does |
| Dashed strip between layers | How the upper layer reaches the lower one; chips name the connection |
| Chips in a box | Parts, or a connection that skips a layer (to the registries, to the Docker API) |
| Dashed frame in a band | The provider or resource that holds the boxes: GitHub; Testcontainers on the runner's Docker |
| Layers 3 to 5 | The `ubuntu-latest` runner: the CI environment, inside GitHub the provider |
| Dashed border | External registry |
| Colour | Blue: our code running, the Gradle build and the test JVMs, and the branch it builds. Green: stores. Purple: platform containers started by a test. Grey: people and registries |

## Connections

Each row is one connection, from the element that opens it to its target.

| From | To | What | Protocol |
|---|---|---|---|
| Maintainer or coding agent | crypto-swap `main` | Squash merge | Push to `main` |
| Gradle, `make check` | crypto-swap `main` | Checkout, started by the push | HTTPS |
| Gradle, `make check` | Actions cache | Restore and save | HTTPS |
| Gradle, `make check` | Package registries | Dependencies, toolchains | HTTPS |
| Gradle, `make check` | Test JVMs | Forks | – |
| Test JVMs | Docker on the runner | Start containers | Docker API |
| Docker on the runner | Docker Hub | Pull pinned tags | HTTPS |
| Test JVMs | mysql 8.4 | JDBC | Random host port |
| Test JVMs | apache/kafka 4.4.0 | Kafka binder | Random host port |
| Test JVMs | temporalio/temporal 1.10.1 | Worker, client | gRPC, random host port |
| Gradle, `make check` | Artifact reports | Upload when the job fails | – |

## What each service's tests start

| Service | MySQL | Kafka | Temporal dev server | WireMock stands in for |
|---|---|---|---|---|
| exchange-service | yes | yes | yes; unit tests use the in-process time-skipping environment | Postmark and the four other services' `/internal/v1` routes |
| custody-service | yes | yes | no | BitGo Express |
| venue-service | yes | yes | no | Binance |
| ledger-service | yes | yes | no | none |
| compliance-service | yes | yes | no | Didit |

Each Spring test context in each suite starts its own containers on random host ports. Suites of all five services, and a service's `integrationTest` and `businessTest`, run at the same time (ADR-0016). No test reaches a vendor or the internet, other than registries for images and dependencies.

## Gate versus CI

| | Workstation gate | CI |
|---|---|---|
| Trigger | `/issue-to-pr` step 7, or by hand | Push to `main` (`check.yml`); never a pull request |
| Host | Laptop or agent worktree; Docker from the active context (OrbStack, Colima, Rancher) | `ubuntu-latest`, 30-minute timeout |
| Source | The branch's last commit | The squash commit on `main` |
| Build cache | Local `~/.gradle/caches`; configuration cache kept | Restored from the last `main` run; configuration cache not kept (no encryption key, no secrets) |
| Secrets | None used | None; `permissions: contents: read` |
| Result | Gate file `<sha> <exit code>` under the git common directory | Run status, read by the next `/issue-to-pr` run; reports uploaded on failure |

## Narrative

Each push to `main` starts one run, in its own concurrency group, so no run cancels another and every finished run saves the cache for the next. The job reads the Java version from `gradle.properties`, sets up Temurin and Gradle, restores the npm cache keyed on `website/package-lock.json`, and runs `make check`.

A task whose inputs match an earlier result comes from the build cache and starts no container. That includes test tasks: `FROM-CACHE` on `integrationTest` means the same classes and image names passed before. A new image pushed under the same tag is not an input, so it would not rerun a test (`harness.md`).

Testcontainers may also start its own helper container (Ryuk) to clean up; it is not configured in the repository and is not drawn (**assumed**).

## Open questions

1. Should `check.yml` also run on pull requests, so GitHub can require it?
2. Vendor sandbox checks with stored secrets (#47): on which trigger, and with which secrets store?
3. Should image tags be pinned by digest, so a re-published tag cannot change a cached result?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
