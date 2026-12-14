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

![Module dependencies: one column per service build, layers for the website build, application modules, clients, contracts, and the committed OpenAPI file with the shared architecture rules](img/dev_modules_1.svg)

| Notation | Meaning |
|---|---|
| Column | One service's included Gradle build: its application, `-client` and `-api` modules stack in one column |
| Numbered band | One kind of module. An application module depends on its own `-api` below it; on its own `-client` only in `businessTest`. A `-client` depends on its own `-api` |
| Dashed strip between layers | Which dependencies cross that strip; chips name them. Grey chips: test-only dependencies |
| Chips in an application box | Its production dependencies (`implementation` or `api`): its own `-api` and, for exchange, modules in other columns |
| Blue, green, amber | One service's build, in its context-view colour; the website build is blue too |
| Purple | Shared platform build used only by tests |
| Green box in layer 5 | A committed file another build reads |

Every `<service>-client` declares `api project(":<service>-api")`, so a caller of the client sees the contracts. Not shown, to keep the view readable: exchange-service's test fixtures use the test fixtures of all four other `-api` modules. Every service's integration-test source set uses `com.cryptoswap.platform:architecture-rules`; one chip stands for all five.

### Narrative

**Only exchange-service calls other services.** It depends on the four other `-client` modules for `/internal/v1/**` reads, and on `ledger-service-api` directly for Posting events. No other service depends on another service's module. custody-service, venue-service, ledger-service and compliance-service talk to exchange-service only through Kafka. They consume request events whose contracts they own in their own `-api` module.

**Nothing depends on `exchange-service-client`** except exchange-service's own business tests. The website does not use it. It reads exchange-service's committed OpenAPI document as a file, generates a TypeScript client from it (`npm run generate:api`), and a Vitest test fails when the two differ. exchange-service's `OpenApiDriftIntegrationTest` fails when the document differs from what the controllers generate. Between them, a Guest API change and the website's client must land in the same commit.

**Shared code is limited** to contracts, clients and test fixtures (ADR-0008). Domain code is never shared.

## The hexagonal layer rule

Each service carries `ArchitectureTest.java` verbatim from the Architecture Standard, in its integration-test source set. The five copies differ only in the base package (**observed**). The `architectureTest` task runs it, with no Spring context and no container, as part of `fast`. Spotless and Checkstyle skip that file so it stays verbatim.

![The hexagonal layer rule: APPLICATION and INFRASTRUCTURE adapters above DOMAIN, CONTRACTS and CONFIG, checked by the ArchitectureTest rules](img/dev_modules_2.svg)

| Notation | Meaning |
|---|---|
| Numbered band | Layers 1 and 2 are code layers; layer 3 holds the rules that check them |
| Box | A layer, defined by the packages under `com.cryptoswap.<name>` in its chips |
| Box in layer 1 | An adapter layer. It may use only DOMAIN, CONTRACTS and CONFIG below it, never the other adapter layer. For DOMAIN, CONTRACTS, APPLICATION and INFRASTRUCTURE, every direction not shown is refused |
| `uses no other layer` | DOMAIN and CONTRACTS may access no other layer |
| `may use any layer` | CONFIG has no restriction of its own, though it sits in layer 2 |
| Colour | Blue: the domain. Green: contracts. Teal: adapters. Red: the rules that refuse a dependency |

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
