# Saga Flow

How a single order actually moves through all six services — the happy path, then compensation on rejection.

## Shape

Each service reacts to Kafka events independently (**choreography**, not a central orchestrator issuing commands) — but `order-service` is the saga's initiator and the sole owner of the order's overall lifecycle state (`PENDING → SUCCESS`/`CANCELLED`), which is why the module map calls it the "saga entry point."

Every service that publishes an event uses the **transactional outbox** pattern: the domain change and the `OutboxRecord` are written in one database transaction, then a `@Scheduled` poller (`OutboxPublisherService`, default every 500ms, `PESSIMISTIC_WRITE` + `SKIP LOCKED`) ships pending records to Kafka and deletes them only after a confirmed send. This is what makes "the order was created" and "the event was published" atomic without a distributed transaction spanning services.

## Happy path

```text
Client                api-gateway    user-service   order-service   payment-service  restaurant-service
  |                        |              |               |                |                |
  |-- POST /auth/login --->|              |               |                |                |
  |                        |-- gRPC Login->|              |                |                |
  |                        |<--- JWT ------|               |                |                |
  |<---- access token -----|              |               |                |                |
  |                        |              |               |                |                |
  |-- POST /orders ------->|              |               |                |                |
  |   (Bearer JWT)         | [JwtPerimeterGuard verifies   |                |                |
  |                        |  locally, same HMAC secret]   |                |                |
  |                        |------------------------------>|                |                |
  |                        |                        [Order PENDING          |                |
  |                        |                         + OutboxRecord,        |                |
  |                        |                         one transaction]       |                |
  |                        |                                |-- OrderCreatedEvent ----------->|
  |                        |                                |  (order-created-topic)          |
  |<------ 201 Created ----|                                |                |                |
  |                        |                                |                |-- processPaymentSaga
  |                        |                                |                |  [Payment APPROVED
  |                        |                                |                |   + outbox, 1 txn]
  |                        |                                |                |-- PaymentProcessedEvent ->|
  |                        |                                |                | (payment-processed-topic) |
  |                        |                                |                |                |-- processRestaurantStep
  |                        |                                |                |                |  [allocate inventory,
  |                        |                                |                |                |   RestaurantTicket]
  |                        |                                |<-------- RestaurantApprovedEvent-|
  |                        |                                |     (restaurant-approved-topic)  |
  |                        |                        [confirmOrder: SUCCESS] |                |
```

1. `POST /auth/login` (client → `api-gateway-service`) forwards to `AuthenticationController`, which calls `user-service`'s real `Login` gRPC RPC and returns a signed JWT.
2. `POST /orders` (client → `api-gateway-service`, bearer token) is guarded by `JwtPerimeterGuardGatewayFilterFactory`, which verifies the token **locally** against the same HMAC secret `user-service`'s `JwtTokenProvider` signs with — not by calling `user-service`'s `ValidateToken` RPC (see the note below) — then routes to `order-service`, wrapped in a Resilience4j circuit breaker that falls back to `GatewayFallbackController` on downstream failure.
3. `order-service.OrderService.createOrder` builds a `PENDING` `Order` and a matching `OutboxRecord` in one `@Transactional` method. Its poller publishes `OrderCreatedEvent` to `order-created-topic`.
4. `payment-service` consumes `order-created-topic` (`payment-group`) → `PaymentService.processPaymentSaga` creates an `APPROVED` `Payment` + outbox record, then publishes `PaymentProcessedEvent` to `payment-processed-topic`.
5. `restaurant-service` consumes `payment-processed-topic` (`restaurant-group`) → `RestaurantService.processRestaurantStep` allocates inventory and creates a `RestaurantTicket`. Its `OutboxPublisherService` routes to one of **two** topics based on the outbox record's `eventType` (the one place in the repo where outbox routing isn't a single fixed topic):
   - success → `restaurant-approved-topic`
   - insufficient inventory / rejection → `restaurant-rejected-topic`
6. `order-service` consumes `restaurant-approved-topic` (`order-approved-group`) → `confirmOrder` sets the order to `SUCCESS`.

## Compensation (rejection path)

If `restaurant-service` rejects (e.g. insufficient inventory), `RestaurantRejectedEvent` lands on `restaurant-rejected-topic`, and **two** services react to it independently:

- `order-service` (`order-rejected-group`) → `cancelOrder` sets the order to `CANCELLED`.
- `payment-service` (`payment-compensation-group`) → `handleOrderCompensation` — the actual **compensating transaction**: undoing the charge `processPaymentSaga` already committed, because a later step in the saga failed. This is the concrete instance of the pattern the whole repo is a demonstration of.

Both consumers reading the same topic independently is what makes this choreography rather than orchestration: nothing tells `payment-service` to compensate — it decides to, because it's subscribed to the same rejection event `order-service` reacts to.

## Idempotency

Every consumer that mutates state on an inbound event uses a cheap-check-before-load guard (`existsByOrderIdAndStatus`/`existsByOrderId`, then `findById`, then a second status re-check after load) before acting — the same shape repeated across `order-service`, `payment-service`, and `restaurant-service`, since Kafka delivery is at-least-once and a duplicate message must not double-charge or double-allocate inventory.

## Kafka topics at a glance

| Topic | Publisher | Consumer(s) | Consumer group |
| - | - | - | - |
| `order-created-topic` | `order-service` | `payment-service` | `payment-group` |
| `payment-processed-topic` | `payment-service` | `restaurant-service` | `restaurant-group` |
| `restaurant-approved-topic` | `restaurant-service` | `order-service` | `order-approved-group` |
| `restaurant-rejected-topic` | `restaurant-service` | `order-service`, `payment-service` | `order-rejected-group`, `payment-compensation-group` |

## A deliberate gap, flagged not fixed

`user.proto`'s `ValidateToken` RPC has **no real caller anywhere in this repo**. The original plan (recorded in `docs/architecture.md`) was for `api-gateway-service` to call it on every guarded request; what actually got built instead verifies tokens locally via a shared HMAC secret, which is itself a legitimate, commonly-used pattern — but it means a fully-implemented, fully-tested RPC has zero production callers. Recorded as a structural note during the [code review audit](Code-Review-Audit), not fixed: either wire a real caller, or explicitly document local verification as the final design.
