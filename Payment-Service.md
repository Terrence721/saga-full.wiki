# payment-service

Charges on order creation, compensates (refunds) on restaurant rejection. **No HTTP controller** — `actuator`/`web` are kept purely for HTTP health probes; every real interaction is over Kafka.

- **Package:** `io.github.terrence721.saga.payment`
- **Port:** `8082` (`SERVER_PORT`), health only
- **Schema:** `payment_service_schema`
- **Code review status:** not started — see [Code Review Audit](Code-Review-Audit)

## Key classes

| Class | Role |
| - | - |
| `Payment` | `UUID id`/`orderId` (`unique = true` — the idempotency check below depends on at most one payment per order), `BigDecimal amount`, `PaymentStatus` |
| `PaymentStatus` | `APPROVED` / `REFUNDED` / `FAILED` |
| `PaymentService` | `processPaymentSaga` (creates `APPROVED` `Payment` + outbox record) / `handleOrderCompensation` (the saga's compensating transaction) |
| `PaymentRepository` | `findByOrderId`, `existsByOrderId`, `existsByOrderIdAndStatus` — the idempotency-guard shape shared with `order-service` |
| `OutboxRecord` / `OutboxRepository` / `OutboxPublisherService` | Same transactional-outbox shape as `order-service` — no new design here |
| `PaymentConsumerConfig` | Two `@KafkaListener`s |
| `PaymentNotFoundException` | Matches `order-service`'s dedicated-exception-type convention |

## Kafka

| Direction | Topic | Group | Handler |
| - | - | - | - |
| Publish | `payment-processed-topic` | — | `OutboxPublisherService` |
| Consume | `order-created-topic` | `payment-group` | `processPaymentSaga` |
| Consume | `restaurant-rejected-topic` | `payment-compensation-group` | `handleOrderCompensation` — **the compensating transaction** |

`payment-service` is the concrete example of the pattern this whole repo demonstrates: `handleOrderCompensation` undoes a charge that was already committed, triggered by a later saga step failing. Full flow: [Saga Flow](Saga-Flow).

## Notable design choices

- Checking the actual saga dependency graph (not assumed from module ordering) showed `payment-service`, not `restaurant-service`, is the real next link after `order-service` — it consumes `OrderCreatedEvent` and produces the event `restaurant-service` itself depends on, so `restaurant-service` couldn't have been built first.
- Two DTOs present in the structural reference were checked against actual usage and dropped as dead code: one (`PaymentFailedEvent`) was referenced only in an unreachable dispatch comment, the other (`RestaurantPreparedEvent`) nowhere at all.
- The local `OrderStatus` copy's reference source had a spurious 4th value (`PAID`) that `order-service`'s real enum never produces — corrected to the actual 3-value set (`PENDING`/`CANCELLED`/`SUCCESS`).
- A defensive "`OrderCreatedEvent` must be `PENDING`" check was dropped: `OrderService.createOrder` is the only code that ever constructs one, and it's always `PENDING` — the check was unreachable in this system, not a genuine cross-service validation need.
