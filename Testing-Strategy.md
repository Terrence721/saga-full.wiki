# Testing Strategy

## Frameworks

JUnit 5.11.4 (Jupiter) + AssertJ 3.26.3, deliberately matched to what Spring Boot 3.4.1 already managed for `user-service` rather than adopting a newer JUnit 6.x line and splitting the repo across two major versions for no functional reason. `user-contract` (no Spring Boot starter) adds these directly; `user-service` gets them for free via `spring-boot-starter-test`. `junit-platform-launcher` had to be added explicitly to **both** modules — `spring-boot-starter-test` doesn't pull it in on its own, and without it on the test runtime classpath, `useJUnitPlatform()` has no launcher to run discovered tests with.

## Test shapes, by layer

| What's being tested | Pattern used |
| - | - |
| Application context boot | `@SpringBootTest` `contextLoads()` — written as the **first** test for every module, before any business logic (see below for why) |
| JPA repositories | `@DataJpaTest` against embedded H2 — real Hibernate DDL created/dropped per test, not mocked |
| Service-layer business logic | Plain unit tests with Mockito-mocked collaborators, using a real `ObjectMapper` instance rather than a mock, to actually round-trip outbox JSON payloads |
| gRPC service methods (`user-service`) | Hand-written `RecordingStreamObserver` implementing `StreamObserver<T>` directly — `io.grpc.testing.StreamRecorder` is deprecated upstream with **no official replacement** |
| Real wire-level gRPC contract | `InProcessServerBuilder`/`InProcessChannelBuilder` (`.directExecutor()`, grpc-java's own recommended test pattern) — proves messages and `Status` codes survive real (de)serialization, not just a Java method call |
| HTTP controllers | `@WebMvcTest` (servlet modules) / `@WebFluxTest` (`api-gateway-service`) |
| `proto`-only contract module | Serialization round-trip tests (`toByteArray()` → `parseFrom()`) — there's no hand-written Java in `user-contract` to unit test otherwise, since every class is `protoc`-generated |

Every suite in this repo follows the same verification discipline: a real `./gradlew :<module>:test` run confirms it passes, and the suite is then deliberately broken (a wrong assertion, a swapped expected value) and re-run to confirm it actually catches bad data, before being reverted. Assumed-correct-but-never-run is treated as equivalent to untested throughout this repo's history.

## Why `contextLoads()` comes first, now

Every test type above except a real `@SpringBootTest` boot can pass while the module is fundamentally unable to start. That's not hypothetical here: `order-service`'s first `contextLoads()` test failed outright against Spring Boot 3.4.1 under JDK 25 (Spring Framework's own bundled ASM can't parse JDK 25 class files during component scanning), and checking `user-service` directly showed the identical undiscovered risk — no test there had ever booted a real `ApplicationContext` either, despite `compileJava`/`assemble`/`bootJar` all passing repeatedly. Fixed by bumping both modules to Spring Boot 3.5.16. Since then, a minimal `contextLoads()` is written before any business logic for every new module — the cheapest possible check that actually exercises real startup.

## JDK 25 vs. bytecode-touching tooling

A repeated pattern surfaced across three separate incidents while building this repo: tools that read or generate JVM bytecode via bundled ASM/ByteBuddy consistently lagged JDK 25 support, and Spring Boot 3.4.1's dependency management consistently pinned the pre-JDK-25 version of each.

| Tool | Failure | Fix |
| - | - | - |
| Lombok | `NoSuchFieldException: TypeTag :: UNKNOWN` — Lombok hooks `javac`'s undocumented internals to rewrite the AST | Pinned `1.18.42` explicitly (compileOnly + annotationProcessor), overriding Boot's managed `1.18.36` |
| Spring Boot Gradle plugin | `resolveMainClassName` → `Unsupported class file major version 69` — its bundled ASM can't auto-detect a main class from JDK 25 bytecode | `springBoot { mainClass.set(...) }`, skipping the scan entirely |
| Mockito / ByteBuddy | Inline mock maker's ByteBuddy only supports class files up to Java 23 | Pinned `mockito-core`/`mockito-junit-jupiter` to `5.23.0` **and** `byte-buddy`/`byte-buddy-agent` to `1.17.7` — Boot's BOM kept forcing ByteBuddy back down even after the Mockito bump alone |
| Spring Framework itself | Component-scan's own bundled ASM can't parse JDK 25 class files at all — no "just tell it the answer" escape hatch like the Gradle-plugin case | Bumped Spring Boot **3.4.1 → 3.5.16**, repo-wide |

Lesson carried forward: bumping a BOM-managed library's version is not always sufficient on its own — its own transitive dependencies (ByteBuddy, here) may need pinning too, since the BOM's constraint can outrank what the newly-bumped library itself declares it needs. Any *new* bytecode-touching tool added to this repo should be assumed to need the same treatment until proven otherwise.

## Consolidated reporting

A custom root Gradle task, `aggregateTestReport`, reads every module's already-written JUnit XML (`<module>/build/test-results/test/*.xml`) with the JDK's own `DocumentBuilderFactory` — zero third-party dependencies, zero dependency-graph resolution — and merges it into one HTML file. Gradle's built-in `test-report-aggregation` plugin was tried first and abandoned: it needs every subproject's *full* dependency graph resolvable from the root (Spring's BOM, the gRPC BOM, and whatever future modules add), an ongoing maintenance burden that grows with every module.

It deliberately does **not** `dependsOn` the subprojects' `test` tasks — a failed dependency always blocks a dependent task from running at all, `--continue` or not, so a single failing module would silently prevent the report from generating. Workflow is two separate commands, documented in [Getting Started](Getting-Started):

```shell
./gradlew test --continue        # every module runs regardless of others failing
./gradlew aggregateTestReport    # merges whatever's currently on disk, pass or fail
```

Wired into CI: `quality.yml`'s test job runs both, uploads the merged report as a downloadable artifact on every run, and — only on an actual push to `main`, only when content changed, tagged `[skip ci]` — commits a copy to `test-report.html` at the repo root, published live at [terrence721.github.io/saga-full/test-report.html](https://terrence721.github.io/saga-full/test-report.html).

## Current numbers

Test counts change as modules and the [code review audit](Code-Review-Audit) add coverage — the two live sources of truth are the [published test report](https://terrence721.github.io/saga-full/test-report.html) (updated every push to `main`) and [`todo.md`'s Test Coverage Ledger](https://github.com/Terrence721/saga-full/blob/main/todo.md) (updated after every real test run, never an assumed result). This page won't restate a number that'll drift.
