# 04 — Async Stock Change Kafka Event Pipeline with Tracing

**What to build:** Asynchronous stock change publishing and consumption pipeline using Kafka topic `inventory.stock-changes` with OpenTelemetry trace header propagation, enabling WMS event publishing and near real-time inventory updates.

**Blocked by:** 03 — Atomic Stock Reservation API & Cache Invalidation

**Status:** ready-for-agent

- [ ] WMS publisher sends stock change events to Kafka topic `inventory.stock-changes`.
- [ ] `inventory-service` Kafka consumer processes incoming stock change events and updates local PostgreSQL stock state.
- [ ] OpenTelemetry W3C trace context headers are propagated across Kafka producer headers and consumer contexts.
- [ ] Testcontainers integration test verifies end-to-end event publishing, message consumption, stock update, and trace propagation.
