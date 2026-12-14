# Level 3: quality gates

**Reader:** anyone who runs or changes the build. **Question:** what do `make fast` and `make check` run, and what does each step catch?

Sources: `Makefile`, root `build.gradle`, each service's `build.gradle` and `<service>/build.gradle`, `website/build.gradle`, `website/package.json`, and the "Runs today" table in `docs/agents/harness.md` (all **observed**). The target table in `harness.md` describes some checks that are not all wired yet; this page follows what runs.

## Pipeline

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  MF["make fast<br/>[Pipeline: ./gradlew fast]"]:::infra
  MC["make check<br/>[Pipeline: ./gradlew check, at most 4 workers]"]:::infra

  subgraph GFAST["fast [Pipeline: no containers]"]
    subgraph GREPO["Repository-wide [Root build]"]
      F1["verifyVersionPins"]:::component
      F2["verifySharedArchitectureRules"]:::component
      F3["verifyNoFixedTestPorts"]:::component
      F4["verifyCommentRule"]:::component
    end
    subgraph GJAVA["Each service build [Gradle included build]"]
      F5["spotlessCheck"]:::component
      F6["compileJava with Error Prone,<br/>NullAway, -Werror"]:::component
      F7["Checkstyle, comment rule"]:::component
      F8["test: unit tests, Workflow tests,<br/>replay, jqwik Ledger properties"]:::component
      F9["architectureTest: ArchUnit"]:::component
    end
    subgraph GWEB["website [Gradle included build, npm]"]
      F10["prettierCheck"]:::component
      F11["eslint: action-secret rule,<br/>no direct fetch"]:::component
      F12["typecheck: tsc --noEmit"]:::component
      F13["unitTest: Vitest, client drift,<br/>design tokens, axe"]:::component
    end
  end

  subgraph GCHECK["check adds [Pipeline: needs Docker]"]
    C1["integrationTest: Testcontainers<br/>MySQL, Kafka, Temporal, WireMock"]:::component
    C2["businessTest: service on a random port"]:::component
    C3["jacocoTestCoverageVerification<br/>80% line, 70% branch"]:::component
    C4["pitest on domain, 70%"]:::component
    C5["japicmp on each -api module<br/>SKIPPED: no baseline"]:::component
    C6["nextBuild: next build"]:::component
  end

  MF --> GFAST
  MC --> GFAST
  MC --> GCHECK
```

| Shape / style | Meaning |
|---|---|
| Amber | A pipeline entry point (`make` target) |
| Subgraph | A group of steps; the title names the build that owns them |
| Teal | One pipeline step (a Gradle task) |
| `SKIPPED` | Wired, but does nothing today |

The metamodel has no style for pipelines or steps; this view reuses `infra` and `component` for them. The steps in each group run in parallel (`org.gradle.parallel`); the diagram does not show an order.

## What each step catches

| Step | Gate | Catches | Where |
|---|---|---|---|
| `verifyVersionPins` | fast | A version written in a build file, a version catalog, a `gradle.properties` that is not the root's symlink, a wrapper not at `gradleVersion` | Root `build.gradle` |
| `verifySharedArchitectureRules` | fast | A service with no `CryptoSwapArchitectureTest` that applies the shared rules | Root `build.gradle` |
| `verifyNoFixedTestPorts` | fast | A test that fixes a port (`DEFINED_PORT`, WireMock on a number, a local URL with a port), which would break parallel suites (ADR-0016) | Root `build.gradle`, samples in `config/fixed-test-ports/` |
| `verifyCommentRule` | fast | The Checkstyle comment rule drifting from its kept samples | Root `build.gradle`, `config/checkstyle/comment-samples/` |
| `spotlessCheck` | fast | Java not in the project format (Eclipse profile, import order, 120 columns) | Each service, `config/spotless/` |
| `compileJava` + Error Prone + NullAway | fast | Error Prone bug patterns; a possible null in `com.cryptoswap` production code or test fixtures (JSpecify mode); any javac warning, because of `-Werror` | Each service's root `build.gradle` |
| Checkstyle | fast | Style breaches, a `TODO` without an issue number, any Java comment outside the allow-list (#149) | `config/checkstyle/checkstyle.xml` |
| `test` (unit) | fast | Behaviour; Stage-to-Status and state machine transitions; Exchange ID randomness; Workflow logic on Temporal's time-skipping environment; a Workflow change that no longer replays a recorded history (ADR-0030); Ledger Postings that do not balance (jqwik). A test that hangs fails after 2 minutes | Each service |
| `architectureTest` | fast | A broken layer direction, a framework type in the domain, entities or controllers in the wrong package, field injection, system clock, `double` or `float` in money code, crypto and fiat amounts mixed. See [modules.md](Development-Modules) | `ArchitectureTest`, `TestPackageArchitectureTest`, `CryptoSwapArchitectureTest` in the integration-test source set |
| `prettierCheck` | fast | Website files not in Prettier format | `website/` |
| `eslint` | fast | The action secret named outside a `'use client'` module (ADR-0012); a direct `fetch` instead of the generated client; zero warnings allowed | `website/eslint-rules/`, `eslint.config.mjs` |
| `typecheck` | fast | TypeScript type errors | `website/tsconfig.typecheck.json` |
| `unitTest` (Vitest) | fast | Website behaviour; generated client not byte-for-byte what the committed OpenAPI document generates; stylesheet off the `DESIGN.md` tokens; axe accessibility failures on the money path (ADR-0032) | `website/src/**/*.test.ts(x)` |
| `integrationTest` | check | Persistence, Kafka bindings and dead-letter topics, outbox, webhooks, route admission (public, internal, ops, management port), exchange-service's OpenAPI drift and guest creation rules | Each service, `src/integration-test` |
| `businessTest` | check | End-to-end behaviour of one service through its own `-client`, on a random port | Each service, `src/business-test` |
| `jacocoTestCoverageVerification` | check | Line coverage under 80% or branch coverage under 70% across all test tasks | Each service's application module |
| `pitest` | check | Tests that run code without asserting on it: mutation score under 70% on `domain..` | Each service's application module |
| `japicmp` | check | A binary-incompatible change to a `-api` module since its published baseline. **Skipped today**: every `*ApiBaselineVersion` is empty (#5) | Each `-api` module |
| `nextBuild` | check | A website that does not build for production | `website/build.gradle` |

## Narrative

`make fast` is the inner loop. It needs no Docker. It runs in every agent's Stop hook and at the end of the apply and review steps. Warm, it takes about a second with nothing changed (`harness.md`).

`make check` is the merge gate and the CI job. It adds the container suites and the score gates. Every service's suites run at once; each starts its own MySQL and Kafka containers, and exchange-service also starts a Temporal dev server. They do not clash because no test binds a fixed port (ADR-0016). `bin/check-workers.sh` caps Gradle at 4 workers so the containers do not starve Docker.

The Gradle build cache makes both gates cheap on a second run. A task whose inputs did not change prints `FROM-CACHE` and starts no container. In CI the cache comes from the previous run on `main`.

`make check-changed` (`bin/check-changed.sh`) runs `check` only on builds the branch changed, or everything when a shared file or contract changed. `/issue-to-pr` does not use it.

The rule behind the harness: when a mistake repeats, add a check, not more prose (`harness.md`). Each crypto-swap ArchUnit rule keeps a violating sample in `platform/architecture-rules`, and a test shows the rule rejects it.

## Open questions

1. Idempotency and Deposit Address assignment tests are listed in `harness.md`'s target table but marked "arrives with a later ticket". Which are wired today?
2. japicmp protects nothing until the first `-api` is published. Is #5 still the plan?
3. Coverage and mutation thresholds are per service and fixed (80/70, 70). Is 70% mutation on `domain..` still "to start"?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
