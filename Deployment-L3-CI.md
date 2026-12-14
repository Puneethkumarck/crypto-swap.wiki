# Level 3: CI and the workstation gate

**Reader:** whoever maintains the build or investigates a red `main`. **Question:** where do the tests run, what do they start, and what do they reach?

Sources: `.github/workflows/check.yml`, `Makefile`, `bin/check-workers.sh`, `gradle.properties`, each service's `TestcontainersConfiguration` and test fixtures, `docs/agents/harness.md` (all **observed**).

**One shape, two places.** The merge gate (`make check` on the author's laptop or agent worktree) and CI (`make check` on a GitHub-hosted runner) run the same Gradle build with the same containers. This view draws CI; the table after it lists where the gate differs.

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  DEV(["Maintainer or coding agent<br/>[Persona: employee, agent]"]):::person

  subgraph GHP["GitHub [Provider]"]
    REPO["crypto-swap main<br/>[Resource: repository branch]"]:::container
    GHC[("Actions cache<br/>[Store: Gradle User Home, ~/.npm]")]:::store
    ART[("Artifact reports<br/>[Store: on failure, 7 days]")]:::store
    subgraph RUNNER["ubuntu-latest runner [Environment: CI]"]
      GR["Gradle, make check<br/>[Resource: process, at most 4 workers]<br/>Temurin JDK 25, Node from gradle.properties"]:::container
      TJ["Test JVMs<br/>[Resource: one per test task]<br/>Spring contexts of the 5 services,<br/>WireMock on a dynamic port"]:::container
      subgraph DOCKER["Docker on the runner [Resource: Testcontainers]"]
        MY[("mysql 8.4<br/>[Store: one per suite]")]:::store
        KF[("apache/kafka 4.4.0<br/>[Container: platform, one per suite]")]:::infra
        TP["temporalio/temporal 1.10.1<br/>[Container: platform, dev server]<br/>exchange-service only"]:::infra
      end
    end
  end

  DH["Docker Hub<br/>[External system: image registry]"]:::external
  REG["Maven Central, Gradle Plugin Portal,<br/>npm registry, JDK and Node downloads<br/>[External system: registries]"]:::external

  DEV -- "Squash merge [push to main]" --> REPO
  GR -- "Checkout, started by the push [HTTPS]" --> REPO
  GR -- "Restore and save [HTTPS]" --> GHC
  GR -- "Dependencies, toolchains [HTTPS]" --> REG
  GR -- "Forks" --> TJ
  TJ -- "Start containers [Docker API]" --> DOCKER
  DOCKER -- "Pull pinned tags [HTTPS]" --> DH
  TJ -- "JDBC [random host port]" --> MY
  TJ -- "Kafka binder [random host port]" --> KF
  TJ -- "Worker, client [gRPC, random host port]" --> TP
  GR -- "Upload when the job fails" --> ART
```

| Shape / style | Meaning |
|---|---|
| Outer subgraph | Provider; the runner subgraph is the environment; the inner one is Docker on the runner |
| Blue | Our code running: the Gradle build and the test JVMs |
| Amber | Platform container started by a test |
| Green cylinder | Store |
| Dashed border | External registry |
| Arrow | Accesses: from the element that opens the connection to its target |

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
