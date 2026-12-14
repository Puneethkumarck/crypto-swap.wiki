# Modules and the layer rule

**Reader:** anyone changing a build file, a contract or a package. **Question:** how is the repository split into builds and modules, who depends on whom, and which dependency directions does the build refuse?

Sources: `settings.gradle`, each service's `settings.gradle` and module `build.gradle`, `website/build.gradle`, each service's `ArchitectureTest.java`, `platform/architecture-rules` (all **observed**).

## The composite build

The root build has no source of its own. `settings.gradle` includes seven builds: `platform/architecture-rules`, the five services, and `website`. The root tasks `spotlessApply`, `fast` and `check` run the task of the same name in every included build, plus four repository-wide checks (ADR-0010).

Each service is its own Gradle build with three modules:

| Module | Holds | Published |
|---|---|---|
| `<service>` | The Spring Boot application, its Flyway migrations, and source sets `main`, `test`, `testFixtures`, `integration-test`, `business-test` | No (boot jar) |
| `<service>-api` | Contracts: request and response models and Kafka events, in `com.cryptoswap.<name>.api.model`. Checked by japicmp | Planned (#5) |
| `<service>-client` | An OpenFeign client for the service's `/internal/v1/**` routes, on `feign-java11` | Planned (#5) |

Every included build reads the one root `gradle.properties` through a symlink, so all versions are pinned in one place. A dependency on another build's module names no version: the composite build substitutes the included build.

## Module dependencies

```mermaid
flowchart LR
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  subgraph BEX["exchange-service [Gradle build]"]
    EXS["exchange-service<br/>[Module: application]"]:::container
    EXA["exchange-service-api<br/>[Module: contracts]"]:::component
    EXC["exchange-service-client<br/>[Module: Feign client]"]:::component
    OAD[("openapi/guest-api.json<br/>[File: committed OpenAPI document]")]:::store
  end
  subgraph BCU["custody-service [Gradle build]"]
    CUS["custody-service<br/>[Module: application]"]:::container
    CUA["custody-service-api"]:::component
    CUC["custody-service-client"]:::component
  end
  subgraph BVE["venue-service [Gradle build]"]
    VES["venue-service<br/>[Module: application]"]:::container
    VEA["venue-service-api"]:::component
    VEC["venue-service-client"]:::component
  end
  subgraph BLE["ledger-service [Gradle build]"]
    LES["ledger-service<br/>[Module: application]"]:::container
    LEA["ledger-service-api"]:::component
    LEC["ledger-service-client"]:::component
  end
  subgraph BCO["compliance-service [Gradle build]"]
    COS["compliance-service<br/>[Module: application]"]:::container
    COA["compliance-service-api"]:::component
    COC["compliance-service-client"]:::component
  end
  ARCH["architecture-rules<br/>[Gradle build: platform, test fixture]"]:::infra
  WEB["website<br/>[Gradle build: Next.js, npm]"]:::container

  EXS --> EXA
  EXC --> EXA
  CUS --> CUA
  CUC --> CUA
  VES --> VEA
  VEC --> VEA
  LES --> LEA
  LEC --> LEA
  COS --> COA
  COC --> COA

  EXS -- "implementation" --> VEC
  EXS -- "implementation" --> CUC
  EXS -- "implementation" --> COC
  EXS -- "implementation" --> LEC
  EXS -- "implementation, events" --> LEA

  EXS -. "businessTest" .-> EXC
  CUS -. "businessTest" .-> CUC
  VES -. "businessTest" .-> VEC
  LES -. "businessTest" .-> LEC
  COS -. "businessTest" .-> COC

  EXS -. "integrationTest, all five services" .-> ARCH
  EXS -. "generates in integrationTest" .-> OAD
  WEB -- "generated client from, file input" --> OAD
```

| Shape / style | Meaning |
|---|---|
| Subgraph | One included Gradle build |
| Blue | Application module, or the website build |
| Teal | Library module (`-api` contracts or `-client`) |
| Amber | Shared platform build used only by tests |
| Green cylinder | A committed file another build reads |
| Solid arrow | Production dependency (`implementation` or `api`), from the module that depends to the one it needs |
| Dotted arrow | Test-only dependency |

Every `<service>-client` declares `api project(":<service>-api")`, so a caller of the client sees the contracts. Not drawn, to keep the view readable: exchange-service's test fixtures use the test fixtures of all four other `-api` modules; every service's integration-test source set uses `com.cryptoswap.platform:architecture-rules` (one arrow stands for all five).

### Narrative

**Only exchange-service calls other services.** It depends on the four other `-client` modules for `/internal/v1/**` reads, and on `ledger-service-api` directly for Posting events. No other service depends on another service's module. custody-service, venue-service, ledger-service and compliance-service talk to exchange-service only through Kafka. They consume request events whose contracts they own in their own `-api` module.

**Nothing depends on `exchange-service-client`** except exchange-service's own business tests. The website does not use it. It reads exchange-service's committed OpenAPI document as a file, generates a TypeScript client from it (`npm run generate:api`), and a Vitest test fails when the two differ. exchange-service's `OpenApiDriftIntegrationTest` fails when the document differs from what the controllers generate. Between them, a Guest API change and the website's client must land in the same commit.

**Shared code is limited** to contracts, clients and test fixtures (ADR-0008). Domain code is never shared.

## The hexagonal layer rule

Each service carries `ArchitectureTest.java` verbatim from the Architecture Standard, in its integration-test source set. The five copies differ only in the base package (**observed**). The `architectureTest` task runs it, with no Spring context and no container, as part of `fast`. Spotless and Checkstyle skip that file so it stays verbatim.

```mermaid
flowchart TB
  classDef person fill:#e5e7eb,stroke:#374151
  classDef external fill:#d1d5db,stroke:#374151,stroke-dasharray:4
  classDef container fill:#bfdbfe,stroke:#1e3a8a
  classDef component fill:#ccfbf1,stroke:#115e59
  classDef store fill:#bbf7d0,stroke:#166534
  classDef infra fill:#fde68a,stroke:#92400e

  APP["APPLICATION<br/>[Layer: inbound adapters]<br/>application.controller, .stream, .job, .security"]:::component
  INF["INFRASTRUCTURE<br/>[Layer: outbound adapters]<br/>infrastructure.db, .client, .stream, .workflow"]:::component
  CFG["CONFIG<br/>[Layer]<br/>application.config"]:::component
  DOM["DOMAIN<br/>[Layer: model, services, ports]<br/>domain"]:::container
  CON["CONTRACTS<br/>[Layer]<br/>api.model"]:::store

  APP --> DOM
  APP --> CON
  APP --> CFG
  INF --> DOM
  INF --> CON
  INF --> CFG
```

| Shape / style | Meaning |
|---|---|
| Box | A layer, defined by the packages under `com.cryptoswap.<name>` listed in it |
| Arrow | An allowed dependency direction. For DOMAIN, CONTRACTS, APPLICATION and INFRASTRUCTURE, every direction not drawn is refused. CONFIG has no restriction of its own: it may use any layer |
| Blue | The domain, which may access no other layer |
| Green | Contracts, which may access no other layer |

The rules in each `ArchitectureTest`:

| Rule | Refuses |
|---|---|
| `layersRespectDependencyDirection` | DOMAIN or CONTRACTS using any other layer; APPLICATION or INFRASTRUCTURE using anything but CONTRACTS, CONFIG and DOMAIN. So an inbound adapter never calls an outbound adapter directly |
| `domainIsFrameworkFree` | The domain using JPA, Spring Web, Spring Cloud, Spring Messaging, Spring Kafka, Spring Data, Namastack, Feign or Jackson |
| `domainUsesSpringOnlyForWiringAndTransactions` | Any Spring type in the domain other than `org.springframework.stereotype` and `org.springframework.transaction` (ADR-0010 allows these) |
| `entitiesStayInPersistenceAdapters` | A JPA `@Entity` outside `infrastructure.db` |
| `controllersStayInApplication` | A `@RestController` outside `application.controller` |
| `adaptersImplementDomainPorts` | An `*Adapter` in `infrastructure` that implements no domain port |
| `generalCodingRules` | Standard streams, `java.util.logging`, field injection, generic exceptions |

Two more test classes run in the same task:

| Test | Rules | Source |
|---|---|---|
| `TestPackageArchitectureTest` | The structure of each service's test packages | Each service |
| `CryptoSwapArchitectureTest` | `timeComesFromAnInjectedClock` (no system clock in domain or jobs, ADR-0011); `noBinaryFloatingPoint` (no `double` or `float` in domain, contracts or persistence, ADR-0013); `cryptoAndFiatAmountsStayApart` (no `CryptoAmount` or `Asset` beside `Money` or `CurrencyCode`, ADR-0013) | Rules in `platform/architecture-rules`; each has violating and compliant samples that the platform's own test checks |

While a service's `domain` package has no class yet, the build sets `archunit.archRule.failOnEmptyShould=false` so the domain rules pass; they switch on by themselves with the first class.

## Open questions

1. `-api` and `-client` modules are meant to be published (#5). Until they are, nothing outside this repository can use them, and japicmp has no baseline. Is publishing still needed while every consumer is in the monorepo?
2. venue-service and ledger-service topic names take an optional `RESOURCE_NAME_PREFIX`; the others do not. Is a shared-Kafka deployment with prefixes intended?

---
_Generated from [`docs/architecture`](https://github.com/Puneethkumarck/crypto-swap/tree/main/docs/architecture) in the repository, which is the source of truth. Edit there, not here._
