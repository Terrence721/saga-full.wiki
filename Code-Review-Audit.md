# Code Review Audit

> [!NOTE]
> This is a simulation of a real-world code review, run against this repo's own code.

A file-by-file audit of every source file in every module, run after the initial build-out was complete. Full write-up per file: [`docs/code-review.md`](https://github.com/Terrence721/saga-full/blob/main/docs/code-review.md). Live status/tracking: [`todo.md`'s per-file tables](https://github.com/Terrence721/saga-full/blob/main/todo.md) and [issue #17](https://github.com/Terrence721/saga-full/issues/17) (parent tracking issue, one sub-issue per module, #18–#23).

## Process

- **One file, one PR.** Every `.java` source file under `src/main/java` (plus `user-contract`'s `.proto` contract) gets its own row in `todo.md`'s per-module table, its own sub-issue documenting findings, and its own real PR — whether it carries a fix or just records a clean review. The repo owner reviews and merges every PR; nothing is self-merged.
- **One module at a time**, in the same dependency order the modules were originally built: `user-contract` → `user-service` → `order-service` → `payment-service` → `restaurant-service` → `api-gateway-service`.
- **Severity/category scheme** matches this author's other portfolio repos: severity is `critical`/`high`/`medium`/`low`, category is `Security`/`Reliability`/`Correctness`/`Maintainability`.
- Tracked on the same GitHub Project board (Backlog/Planned/In Progress/Verification & QA/Done) as the rest of this repo's work.

## Scope

73 files across 6 modules: `user-contract` (1), `user-service` (10), `order-service` (15), `payment-service` (14), `restaurant-service` (18), `api-gateway-service` (15).

## Status

| Module | Files | Status |
| - | - | - |
| `user-contract` | 1/1 | ✅ Complete — 0 real bugs, 1 structural note |
| `user-service` | 10/10 | ✅ Complete — 5 real findings fixed, 2 structural notes |
| `order-service` | 0/15 | 🔜 Up next |
| `payment-service` | 0/14 | Not started |
| `restaurant-service` | 0/18 | Not started |
| `api-gateway-service` | 0/15 | Not started |

*(This table reflects a point-in-time snapshot. For current status, check [`todo.md`](https://github.com/Terrence721/saga-full/blob/main/todo.md)'s "Code review — per-file tracking" section, which is updated as each file's PR merges.)*

## Real findings so far

### `user-contract` — structural note, no fix

**`ValidateToken` has zero real callers anywhere in the repo.** The original plan (`docs/architecture.md`, Phase 7) was for `api-gateway-service` to call it on every guarded request; what actually got built verifies tokens locally against a shared HMAC secret instead. Not a defect — the RPC is correctly implemented and tested, and local verification is itself legitimate — but it's tested API surface built against a stated intent that was never actually wired up. Flagged for a decision: wire a real caller, or document local verification as the deliberate final design. See [Saga Flow](Saga-Flow) for the mechanism as it actually works today.

### `user-service` — 5 real findings, all fixed

| File | Finding | Fix |
| - | - | - |
| `SecurityConfig.java` | Real test-coverage gap: `BCryptPasswordEncoder.encode()` was never exercised anywhere in the repo — no registration RPC exists, and every test mocking `PasswordEncoder` used a literal placeholder hash | Added a real `encode()`/`matches()` round-trip test, plus a negative case |
| `GrpcExecutor.java` | **Security (CWE-203, login enumeration)**: unknown-email / wrong-password / inactive-account each returned a distinguishable gRPC status | Collapsed to one generic `UNAUTHENTICATED` for all three |
| `UserGrpcServiceImpl.java` | **Security (CWE-208, timing side-channel)**, the enumeration finding's sibling: `passwordEncoder.matches()` only ran on the "user found" path, making the two branches distinguishable by response time | Now runs on every path at constant cost, including a dummy-hash comparison when no user is found |
| `JwtTokenProvider.java` | Minor efficiency gap: `JWTVerifier` was reconstructed on every call instead of cached | Cached once, matching `api-gateway-service`'s already-established pattern |
| `UserRepository.java` | Real test-coverage gap: zero `@DataJpaTest` coverage existed for this module's only repository | Added a real `@DataJpaTest` suite |

Two structural notes flagged but not fixed — both blocked on a registration flow that doesn't exist in this repo yet: the unused `ValidateToken` RPC (same note as `user-contract`, from the consuming side), and case-sensitive email lookups (no registration flow to normalize case at signup time, so nothing to fix on the read side alone).

## What's next

`order-service` (15 files) is up next, in the same dependency order. Its per-file tracking table (file paths + last-commit SHAs, all `Pending`) is already populated in `todo.md` — no review has started yet, just the bookkeeping.
