# user-service

Identity and authentication. **gRPC only — no HTTP surface at all**, called by `api-gateway-service`.

- **Package:** `io.github.terrence721.saga.user`
- **Port:** `9090` (`GRPC_PORT`)
- **Schema:** `user_service_schema`
- **Depends on:** `user-contract`

## Key classes

| Class | Role |
| - | - |
| `UserGrpcServiceImpl` | Implements `Login` and `ValidateToken` from `user-contract` |
| `GrpcExecutor` | Shared domain-exception → gRPC `Status` mapper both RPCs go through (`java.util.function.Supplier`-based, not the source's Guava dependency) |
| `JwtTokenProvider` | Token creation and verification, split into its own component — `verifyToken` returns `Optional<DecodedJWT>`, empty on any failure, never throws |
| `User` | JPA entity — `UUID id` (Hibernate-native `@GeneratedValue`), unique `email`, `password_hash`, `active` |
| `UserRepository` | `JpaRepository<User, UUID>` |
| `SecurityConfig` | Exposes a `BCryptPasswordEncoder` bean (via `spring-security-crypto`, not a standalone `jbcrypt`-style dependency) |
| `UserNotFoundException` / `InvalidCredentialsException` / `UserInactiveException` | Three sibling exception types, one per login failure mode |

## Login flow

`Login` checks, in order: user exists (`UserNotFoundException` if not) → user is active (`UserInactiveException` if not) → password matches (`InvalidCredentialsException` if not) → issues a JWT. All three exceptions route through `GrpcExecutor`, which — after a code-review fix — maps **all three** to the same generic `UNAUTHENTICATED` status rather than three distinguishable ones (see below). `passwordEncoder.matches()` now runs on every code path at constant cost, including a dummy-hash comparison when no user is found at all, so response timing doesn't leak which branch was hit either.

`ValidateToken` never throws — see [User-Contract](User-Contract) for why — but has no real caller yet; `api-gateway-service` verifies tokens locally instead (see [Saga Flow](Saga-Flow)).

## Config

`app.jwt.secret` has **no baked-in default** (must come from the `JWT_SECRET` env var); `app.jwt.issuer` defaults to `saga-ecosystem-auth`, `app.jwt.expiration-ms` to `3600000` (1 hour). `default` profile runs against in-memory H2; `postgres` profile points at `user_service_schema`.

## Real fixes from the code review audit

Both are real security fixes, not just cleanup — full detail in [Code Review Audit](Code-Review-Audit):

- **CWE-203, login enumeration**: `GrpcExecutor` used to let `UserNotFoundException`/`InvalidCredentialsException`/`UserInactiveException` surface as three distinguishable gRPC statuses (`NOT_FOUND`/`UNAUTHENTICATED`/`PERMISSION_DENIED`), letting a caller enumerate which emails were registered and which accounts were disabled. Collapsed to one generic `UNAUTHENTICATED`.
- **CWE-208, its timing-side-channel sibling**: fixed in `UserGrpcServiceImpl` by running the password comparison on every path at constant cost.
- `SecurityConfig`'s `BCryptPasswordEncoder.encode()` had never been exercised by any test in the repo (no registration RPC exists) — a real coverage gap, not a bug, fixed with a dedicated round-trip test.
- `UserRepository` had zero `@DataJpaTest` coverage — fixed.
- `JwtTokenProvider` reconstructed its `JWTVerifier` on every call instead of caching it — a minor efficiency fix, now matching `api-gateway-service`'s established pattern.

Two structural notes flagged but not fixed, both blocked on a registration flow that doesn't exist in this repo: the unused `ValidateToken` RPC, and case-sensitive email lookups.

## Real bug found before the audit

`spring-grpc`'s BOM was silently downgrading `protobuf-java` below what `user-contract`'s generated code needs, on this module's **actual runtime classpath** — invisible until a test first constructed a generated message at runtime. Detail in [Architecture Overview](Architecture-Overview).

## JDK 25 note

This was the first module in the repo to use Lombok annotations, and the first to actually boot a Spring `ApplicationContext` in a test — both surfaced real JDK-25-vs-tooling incompatibilities. See [Testing Strategy](Testing-Strategy).
