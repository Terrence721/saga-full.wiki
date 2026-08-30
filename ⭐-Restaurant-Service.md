`restaurant-service` allocates inventory and makes the saga's approve/reject decision — Kafka-driven only, no HTTP controller. Topics, port, and schema are on the **[services-reference.html](https://terrence721.github.io/saga-full/diagrams/services-reference.html)** diagram, which also covers the one real structural fork here: its outbox publisher routes to **one of two topics** by `eventType`, not a single fixed topic like every other service in this repo.

`InventoryItem` is the one entity in this repo that doesn't follow the UUID-surrogate-key convention used everywhere else — its `itemCode` is a genuine natural business key, kept as a `String` deliberately.

This module's Kafka wiring is what closes the full saga chain end-to-end: `order-service` → `payment-service` → `restaurant-service`, with both upstream services reacting independently to this module's decision. See [Saga Flow](./⭐-Saga-Flow).

`InventoryItem` rows are pre-seeded (`data.sql`, 10 items, two deliberately low-stock) — a real gap the code-review audit caught: nothing else in this repo ever creates one, so without the seed, every real order would hit `ITEM_NOT_FOUND` unconditionally, the module's core function unreachable in any actual run.

`RestaurantTicket.order_id` also had no unique constraint backstopping the `existsByOrderId` idempotency guard `RestaurantService` uses against duplicate Kafka delivery — a real gap given `RestaurantConsumerConfig`'s plain at-least-once `@KafkaListener`, fixed to match `payment-service`'s identical, already-constrained pattern.

Two more real findings, both the third occurrence of a gap already fixed in `order-service`/`payment-service`: `OutboxPublisherService`'s Kafka send blocked unbounded with no timeout, and `RestaurantConsumerConfig` had no `DefaultErrorHandler` at all, so an uncaught exception fell through to Spring Kafka's default retry/drop. Both fixed to match the identical pattern already established in the sibling modules. This module's audit is 17/18 files in — see [`docs/code-review.md`](https://github.com/Terrence721/saga-full/blob/main/docs/code-review.md).
