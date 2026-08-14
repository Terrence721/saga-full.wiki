`restaurant-service` allocates inventory and makes the saga's approve/reject decision — Kafka-driven only, no HTTP controller. Topics, port, and schema are on the **[services-reference.html](https://terrence721.github.io/saga-full/diagrams/services-reference.html)** diagram, which also covers the one real structural fork here: its outbox publisher routes to **one of two topics** by `eventType`, not a single fixed topic like every other service in this repo.

`InventoryItem` is the one entity in this repo that doesn't follow the UUID-surrogate-key convention used everywhere else — its `itemCode` is a genuine natural business key, kept as a `String` deliberately.

This module's Kafka wiring is what closes the full saga chain end-to-end: `order-service` → `payment-service` → `restaurant-service`, with both upstream services reacting independently to this module's decision. See [Saga Flow](./⭐-Saga-Flow).
