# Getting Started

## Prerequisites

- JDK 25 (Eclipse Temurin). That's it — nobody building this repo needs Gradle installed system-wide: the wrapper (`./gradlew`) is pinned to **Gradle 9.7.0**, the version confirmed to run its Kotlin DSL compiler correctly on JDK 25 (earlier wrapper versions fail outright trying to parse the JDK 25 version string).
- Docker, only if you want to run a service against real Postgres/Kafka instead of the in-memory test stack.

## Build

```shell
./gradlew build
```

Or a single module:

```shell
./gradlew :api-gateway-service:compileJava
```

## Test

```shell
./gradlew test
```

Per module:

```shell
./gradlew :order-service:test
```

### Consolidated report (all modules, one file)

```shell
./gradlew test --continue
./gradlew aggregateTestReport
```

Output: `build/reports/tests/aggregate/index.html`. **Run as two separate commands** — `aggregateTestReport` deliberately does not depend on the `test` tasks, so a single failing module can't block report generation; `--continue` is what lets every module's tests run independently of one another. See [Testing Strategy](Testing-Strategy) for why.

The live, CI-updated version of this report is published at [terrence721.github.io/saga-full/test-report.html](https://terrence721.github.io/saga-full/test-report.html) — kept current automatically on every push to `main`.

## Running against real Postgres + Kafka

Tests use H2 in-memory and don't need any of this. To run a module against real infrastructure (e.g. `bootRun`):

```shell
docker compose up -d
```

Brings up two containers — `postgres-db` and `kafka-broker`, no per-service containers yet. A schema-init script (`docker/init-schemas.sql`) creates each service's Postgres schema automatically on first startup: `user_service_schema`, `order_service_schema`, `payment_service_schema`, `restaurant_service_schema`.

> [!IMPORTANT]
> `postgres-db` maps to **host port 5433**, not the standard 5432 — deliberately, to avoid colliding with another project's always-running Postgres container. `kafka-broker` uses the standard `9092` and needs no override.

Activate the `postgres` profile and point at the remapped port:

```shell
SPRING_PROFILES_ACTIVE=postgres DATABASE_PORT=5433 ./gradlew :order-service:bootRun
```

Tear down with `docker compose down` when finished.

### Start order matters

If you're bringing up multiple services against the live stack, start **`user-service` and `order-service` first** — `api-gateway-service` needs `user-service` reachable over gRPC, and `payment-service`/`restaurant-service` need `order-service`'s Kafka events flowing before there's anything for them to react to.

### Service ports

| Service | Port | Protocol |
| - | - | - |
| `api-gateway-service` | `8080` (`GATEWAY_PORT`) | HTTP |
| `order-service` | `8081` (`SERVER_PORT`) | HTTP |
| `payment-service` | `8082` (`SERVER_PORT`) | HTTP (health only — no controller) |
| `restaurant-service` | `8083` (`SERVER_PORT`) | HTTP (health only — no controller) |
| `user-service` | `9090` (`GRPC_PORT`) | gRPC only, no HTTP surface |

## Commit conventions

`<type>(<scope>): <subject>` — type is one of `build`/`ci`/`docs`/`feat`/`fix`/`perf`/`refactor`/`style`/`test`; scope is the module name (`api-gateway-service`, `order-service`, `payment-service`, `restaurant-service`, `user-service`, `user-contract`). Full detail, including PR/bug-report/feature-proposal conventions, in [`CONTRIBUTING.md`](https://github.com/Terrence721/saga-full/blob/main/CONTRIBUTING.md).
