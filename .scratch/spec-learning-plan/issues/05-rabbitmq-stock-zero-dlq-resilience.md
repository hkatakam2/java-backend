# 05 — RabbitMQ Stock-Zero Guaranteed Delivery, DLQ & Circuit Breakers

**What to build:** Critical stock-depletion alerting system using RabbitMQ direct exchange `critical.sku.exchange` with per-message acknowledgment, exponential backoff retries with randomized jitter, Dead Letter Queue (DLQ) routing after 3 retries, and Resilience4j circuit breakers wrapping external REST calls.

**Blocked by:** 04 — Async Stock Change Kafka Event Pipeline with Tracing

**Status:** ready-for-agent

- [ ] Critical stock-zero events are published to RabbitMQ exchange `critical.sku.exchange` with direct routing key binding.
- [ ] RabbitMQ consumer processes stock-zero events with explicit per-message manual acknowledgment (`ACK`/`NACK`).
- [ ] Failed message processing triggers Resilience4j exponential backoff retries (initial delay 500ms, 2.0 multiplier, 0.5 jitter) up to 3 retries before routing to DLQ.
- [ ] Resilience4j circuit breakers wrap downstream REST calls to fail fast during downstream service outages.
- [ ] Integration tests verify DLQ delivery after max retries and circuit breaker state changes upon failures.
