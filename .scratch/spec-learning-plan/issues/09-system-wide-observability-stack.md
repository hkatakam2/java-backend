# 09 — System-Wide Observability Stack (Prometheus, OpenTelemetry & Grafana)

**What to build:** Comprehensive system observability including OpenTelemetry distributed tracing across HTTP, Kafka, and PostgreSQL, Micrometer Prometheus metrics export (`http_server_requests_seconds`, `kafka_consumer_records_lag`, `dlq_messages_total`), and pre-configured Grafana dashboards with P95 latency alerts (>200ms).

**Blocked by:** 
- 05 — RabbitMQ Stock-Zero Guaranteed Delivery, DLQ & Circuit Breakers
- 07 — SaaS Subscription Billing Flink Stream Processing Topology

**Status:** ready-for-agent

- [ ] OpenTelemetry SDK configured for end-to-end trace propagation across microservice HTTP endpoints, Kafka records, and database queries.
- [ ] Micrometer Prometheus metrics exported covering request latencies (P50/P95/P99), Kafka consumer lag, and DLQ message counts.
- [ ] Grafana provisioned with pre-built dashboards visualizing operational metrics and configured with alert rules triggering when P95 latency exceeds 200ms.
- [ ] Verification tests ensure metrics endpoints export valid Prometheus metrics and trace IDs correlate requests across services.
