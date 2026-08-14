# order-service

The saga's entry point and the sole owner of an order's overall lifecycle state.

- **Package:** `io.github.terrence721.saga.order`
- **Port:** `8081` (`SERVER_PORT`), HTTP
- **Schema:** `order_service_schema`
- **Code review status:** up next (0/15 files) — see [Code Review Audit](Code-Review-Audit)

## HTTP

| Method | Path | Behavior |
| - | - | - |
| `POST` | `/orders` | `@Valid @RequestBody CreateOrderRequest` → `OrderService.createOrder` → `201 Created`, returns the `Order` entity directly |

`OrderController` trusts `CreateOrderRequest.customerId` directly rather than a separately-authenticated identity — there's no gateway trust-boundary header wired in yet (a tracked gap, not an oversight; `api-gateway-service`'s `JwtPerimeterGuardGatewayFilterFactory` guards the route but doesn't currently inject a verified caller identity for `order-service` to trust instead).

## Key classes

| Class | Role |
| - | - |
| `Order` | `UUID id`/`customerId`, `BigDecimal totalAmount` (`precision=19,scale=2`), `OrderStatus` |
| `OrderStatus` | `PENDING` → `CANCELLED` \| `SUCCESS` |
| `OrderService` | `createOrder` (builds `PENDING` + outbox record, one `@Transactional` method), `confirmOrder`/`cancelOrder` (double-guard idempotency: cheap `existsByIdAndStatus` check, then `findById`, then a second status re-check after load) |
| `OutboxRecord` / `OutboxRepository` | Transactional outbox — `findByOrderByCreatedTimeAsc`, `PESSIMISTIC_WRITE` + `SKIP LOCKED` |
| `OutboxPublisherService` | `@Scheduled` poller → `KafkaTemplate<String, String>` — ships the outbox row's raw JSON as-is, no deserialize/reserialize round trip |
| `OrderConsumerConfig` | Two `@KafkaListener`s, manual `ObjectMapper.readValue` deserialization, symmetric with the publisher |
| `OrderRepository` | `existsByIdAndStatus` |

## Kafka

| Direction | Topic | Group | Handler |
| - | - | - | - |
| Publish | `order-created-topic` | — | `OutboxPublisherService` |
| Consume | `restaurant-approved-topic` | `order-approved-group` | `confirmOrder` → `SUCCESS` |
| Consume | `restaurant-rejected-topic` | `order-rejected-group` | `cancelOrder` → `CANCELLED` |

Full end-to-end flow: [Saga Flow](Saga-Flow).

## Notable design choices

- `BigDecimal`, not `double`, for `totalAmount` — see [Architecture Overview](Architecture-Overview).
- `spring-kafka` directly, not the structural reference's Spring Cloud Stream binder — this repo only ever targets Kafka.
- `traceId`/`spanId` columns deliberately **not** carried into `OutboxRecord` — no OTel collector exists yet to populate them.
- The reference source's `RestaurantTicketStatus` enum was checked and confirmed unreferenced anywhere in `order-service` — deliberately dropped rather than carried over as dead code.
- `OrderConsumerConfigTest` has no equivalent in the structural reference; added new, since Spring Cloud Stream's functional-bean testing pattern doesn't apply to a plain `@KafkaListener`.

## Security fix (post-deployment, CodeQL)

`OrderController.createOrder`'s log line used to interpolate the entire `CreateOrderRequest` record, including `itemCode` — an unvalidated, unbounded `String` straight off the public request body — creating a log-injection surface (CWE-117). Fixed by logging fields individually, with `itemCode` sanitized (`\r`/`\n` stripped). This was the only call site of its kind found across all five modules. Detail: [Architecture Overview](Architecture-Overview).
