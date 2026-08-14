# restaurant-service

Inventory allocation and the saga's approve/reject decision. **No HTTP controller** — Kafka-driven only, `actuator`/`web` kept for health probes.

- **Package:** `io.github.terrence721.saga.restaurant`
- **Port:** `8083` (`SERVER_PORT`), health only
- **Schema:** `restaurant_service_schema`
- **Code review status:** not started — see [Code Review Audit](Code-Review-Audit)

## Key classes

| Class | Role |
| - | - |
| `RestaurantTicket` | `UUID id`/`orderId`, `RestaurantTicketStatus` |
| `RestaurantTicketStatus` | `PREPARING` / `REJECTED` |
| `InventoryItem` | Natural-key `String itemCode` — **the one entity in this repo that doesn't follow the UUID-surrogate-key convention**, deliberately: `itemCode` is a genuine business key, not a generated one |
| `InventoryStatus` | `ALLOCATED` / `INSUFFICIENT_STOCK` / `ITEM_NOT_FOUND` |
| `RestaurantService` | `processRestaurantStep` — validates the inbound event, allocates inventory, creates the ticket, decides approve/reject |
| `RestaurantInventoryService` | Stock-deduction logic, covered by its own dedicated test suite (no equivalent in the structural reference) |
| `RestaurantTicketRepository` | `existsByOrderId` — deliberately **no** `findByOrderId`: nothing here needs to load and mutate an existing ticket, since this service produces the saga's decision rather than being the target of a later compensating action |
| `OutboxPublisherService` | Routes to **one of two topics** by `OutboxRecord.eventType` — the one real fork from `order-service`/`payment-service`'s single-fixed-topic shape |

## Kafka

| Direction | Topic | Group | Handler |
| - | - | - | - |
| Publish (success) | `restaurant-approved-topic` | — | `OutboxPublisherService`, routed by `eventType` |
| Publish (rejection) | `restaurant-rejected-topic` | — | `OutboxPublisherService`, routed by `eventType` |
| Consume | `payment-processed-topic` | `restaurant-group` | `processRestaurantStep` |

An unrecognized `eventType` in the outbox table throws — a real guard, since nothing in `OutboxPublisherService` itself controls what lands in that table. Routing by a plain string column (not by deserializing and re-inspecting the payload) avoids the deserialize-then-reserialize round trip a typed-switch approach would reintroduce. Full flow: [Saga Flow](Saga-Flow).

## Notable design choices

- `RestaurantTicket.orderId` is `UUID`-typed to match `order-service`'s `RestaurantApprovedEvent.ticketId`, which was already `UUID`-typed by the time this module was built — effectively decided by the consuming side before this module existed.
- All 5 DTOs here (including a sealed `RestaurantEvent` interface) are genuinely used — unlike `order-service`'s and `payment-service`'s DTO packages, nothing needed pruning as dead code in this module.
- `RestaurantService.processRestaurantStep` keeps the structural reference's null-field and `quantity`/`amount` validation checks — real defense against a malformed message arriving over shared Kafka infrastructure, not an intra-repo unreachable branch — but drops a `status != APPROVED` check on the inbound `PaymentProcessedEvent`, since `payment-service` never actually publishes one with any other status.
- This module's Kafka wiring **closes the full saga chain end-to-end**: `order-service` → `payment-service` → `restaurant-service`, with both upstream services reacting independently to this module's approve/reject decision.
