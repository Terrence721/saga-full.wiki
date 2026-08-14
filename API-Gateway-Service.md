# api-gateway-service

Reactive edge for the whole system — this repo's only non-servlet module. Handles login, guards the one currently-public order-creation route, and shields downstream failures behind a circuit breaker.

- **Package:** `io.github.terrence721.saga.gateway`
- **Port:** `8080` (`GATEWAY_PORT`), HTTP
- **Stack:** Spring WebFlux/Netty + Spring Cloud Gateway (`webflux` server variant) — needed because a gateway proxies many concurrent downstream calls without tying up a thread per request
- **Code review status:** not started — see [Code Review Audit](Code-Review-Audit)

## Routes

| Route | Path | Guard | Downstream |
| - | - | - | - |
| `auth-token-route` | `POST /auth/login` | none | Forwarded internally to `AuthenticationController` |
| `order-service-route` | `POST /orders` | `JwtPerimeterGuard` | `order-service`, behind a Resilience4j circuit breaker (`orderServiceCircuitBreaker`) falling back to `/fallback/orders` on failure |

Circuit breaker config: count-based sliding window of 10 requests, trips at a 50% failure rate, waits 15s in `OPEN` before a half-open retry (3 permitted calls), automatic `OPEN`→`HALF_OPEN` transition.

## Key classes

| Class | Role |
| - | - |
| `AuthenticationController` | `POST /auth/login` → `UserGrpcClient.login()` → `user-service`'s real `Login` RPC |
| `UserGrpcClient` / `CommonAppConfig` | Wires a `UserIdentityServiceBlockingStub` against `user-service` (`static://<host>:9090`, plaintext, no TLS for local dev) |
| `JwtPerimeterGuardGatewayFilterFactory` | Verifies a bearer token **locally**, against the same `app.jwt.secret`/`issuer` `user-service`'s `JwtTokenProvider` signs with — not via a `ValidateToken` gRPC call (see [User-Contract](User-Contract)) — and injects the verified `user-id` claim as an `X-Perimeter-User-Id` downstream header |
| `GatewayFallbackController` | Serves the circuit breaker's fallback response |
| `UserGrpcExceptionTranslator` | gRPC status → gateway-local exception mapping, checked directly against `user-service`'s own `GrpcExecutor` rather than assumed to line up |
| `GlobalExceptionHandler` | Exception-to-HTTP-status table |

## Auth flow

`AuthRequest` uses `email` as the field name, not `username` — the structural reference's field name was misleading given `user.proto`'s actual `Login` contract, which is email-based.

Full request flow, including how `JwtPerimeterGuard` fits into order creation: [Saga Flow](Saga-Flow).

## Real bug found while porting

`JwtPerimeterGuardGatewayFilterFactoryTest`, run for real rather than assumed to pass on faith, surfaced a genuine bug in the structural reference: two of its three tests asserted an HTTP response status the filter itself never sets — only `GlobalExceptionHandler` sets one, a layer absent from an isolated filter unit test — and failed immediately with `onError` instead of the expected `onComplete`. Rewritten to assert the filter's real, provable contract (`StepVerifier.expectError(...)` + `verifyNoInteractions(filterChain)`), which also caught a second, related mislabeling: a tampered-token case expected `403 Forbidden`, which `GlobalExceptionHandler` actually reserves for `TokenExpiredException` only — a tampered signature maps to `401`.

## Completes the originally-planned backend

This module's completion closed out all five originally-planned service modules with the full saga chain wired end-to-end behind a real security perimeter. What's left in the repo: a register/POS frontend and an unscoped `reservation-service` addition — see the repo's [`todo.md`](https://github.com/Terrence721/saga-full/blob/main/todo.md).
