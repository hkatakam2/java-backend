# Spec: Backend Engineering Learning Plan & System Architecture

## Problem Statement

Engineers preparing for senior backend technical interviews need more than high-level theoretical knowledge; they need hands-on experience with production-grade architecture, workplace trade-offs, and failure scenarios across two distinct domain contexts (E-Commerce Inventory Platform and SaaS Subscription Billing Lifecycle). Without a unified, runnable codebase demonstrating caching strategies, event-driven pipelines, reliability controls, stream processing, and observability, candidates struggle to confidently defend resume claims under intense technical grilling.

## Solution

Build a complete, containerized multi-service repository (`learn-workflow`) featuring:
1. **Inventory Service (E-Commerce)**: A Spring Boot microservice handling high-throughput stock availability checks and reservations using PostgreSQL, Redis cache-aside, Kafka fan-out messaging, RabbitMQ priority routing, DLQ retry resilience, and hourly reconciliation.
2. **Subscription Service (SaaS)**: A Spring Boot microservice with an Apache Flink stream processing pipeline computing real-time subscription lifecycle state machines and materializing read models in Redis.
3. **Ops Dashboard**: A React frontend backed by GraphQL and WebSockets for real-time warehouse inventory monitoring.
4. **Interactive Curriculum**: 18 structured Markdown lessons embedded directly in the repository with real-world workplace context, architectural trade-offs, line-by-line code walk-throughs, and interview Q&As.

---

## User Stories

### Phase 1: Java & Spring Boot Foundation
1. As an inventory system engineer, I want a layered Spring Boot microservice architecture (Controller → Service → Repository), so that business logic is cleanly decoupled from transport layer endpoints.
2. As a client developer, I want a `GET /api/v1/inventory/{skuId}` endpoint, so that I can query real-time stock availability for a specified SKU.
3. As a checkout service, I want a `POST /api/v1/inventory/{skuId}/reserve` endpoint, so that I can atomically decrement stock levels upon customer purchase.
4. As a backend developer, I want a containerized Docker Compose environment with pre-configured Java 17, PostgreSQL, Redis, Kafka, and RabbitMQ, so that I can execute and test services locally without manual setup.

### Phase 2: APIs, Databases & Redis
5. As a database administrator, I want composite indexes on `(sku_id, fulfillment_center_id)` in PostgreSQL, so that availability queries execute without full table scans.
6. As a backend developer, I want HikariCP connection pool configurations explicitly tuned for high concurrency, so that connection exhaustion is avoided under heavy traffic loads.
7. As an inventory service, I want a Redis cache-aside layer with a 30-second TTL for hot SKUs, so that peak read traffic (e.g., flash sales) is offloaded from PostgreSQL.
8. As a backend engineer, I want performance benchmark metrics comparing database-only response times against Redis-cached response times, so that cache effectiveness is empirically verified.

### Phase 3: Messaging & Event-Driven Architecture
9. As a Warehouse Management System (WMS), I want to publish stock change events to a Kafka topic, so that downstream services can asynchronously consume updates without polling.
10. As an inventory service, I want to consume Kafka stock change events and update local stock state, so that availability is updated in near real-time.
11. As a safety stock alert system, I want critical stock-zero events published to a dedicated RabbitMQ exchange with per-message acknowledgment, so that stock depletion notifications receive guaranteed, low-latency delivery.
12. As a product page consumer, I want a RabbitMQ consumer handling stock-zero events, so that depleted products are instantly flagged on the storefront.

### Phase 4: Reliability Engineering
13. As a resilient message consumer, I want failed Kafka and RabbitMQ messages routed to a Dead Letter Queue (DLQ) after 3 retries, so that bad data does not block consumer execution.
14. As an event processor, I want retries to execute using exponential backoff with random jitter, so that downstream systems are protected from thundering herd spikes during recovery.
15. As a service operator, I want circuit breakers wrapping downstream REST calls, so that failures fail fast during downstream outages.
16. As a data integrity engineer, I want an hourly scheduled reconciliation job comparing WMS source-of-truth counts with inventory database records, so that event drift or offset gaps are automatically corrected.

### Phase 5: Stream Processing
17. As a SaaS platform engineer, I want an Apache Flink streaming pipeline consuming subscription billing lifecycle events from Kafka, so that customer subscription state transitions (Active → Churned → Reactivated) are processed statefully in real time.
18. As a subscription status API, I want Flink to materialize computed state machines directly into Redis, so that customer status queries execute with sub-millisecond latency.

### Phase 6: Observability
19. As a site reliability engineer, I want OpenTelemetry distributed tracing enabled across Kafka producers, consumers, and database calls, so that requests can be traced end-to-end.
20. As an engineer on call, I want Prometheus metrics collecting API latencies (P50/P95/P99), consumer lag, and DLQ message counts, so that system degradation can be identified proactively.
21. As an operator, I want Grafana dashboards displaying real-time system metrics and alerting when P95 response latency exceeds 200ms, so that performance issues trigger immediate alerts.

### Phase 7: GraphQL & Dashboards
22. As a warehouse manager, I want a single GraphQL endpoint allowing flexible queries across stock levels, SKU health, and fulfillment state filtered by fulfillment center, so that the dashboard avoids multiple REST round-trips.
23. As a warehouse operator, I want a WebSocket subscription stream delivering live inventory updates to the React `ops-dashboard`, so that critical stock alerts render instantly without manual page refreshes.

### Phase 8: DevOps & Kubernetes
24. As a DevOps engineer, I want multi-stage Dockerfiles for all microservices, so that deployment container images are optimized for minimal size and security.
25. As a cloud developer, I want Helm charts and ArgoCD GitOps pipeline definitions configured for automated rolling deployments, so that releases execute cleanly across environments.

### Phase 9: Educational Curriculum & Interview Readiness
26. As a student preparing for technical interviews, I want 18 interactive Markdown lesson files detailing workplace scenarios, engineering trade-offs, code walk-throughs, and mock interview questions, so that I can master technical defense for technical interviews.

---

## Implementation Decisions

1. **Repository Structure**:
   - `inventory-service/`: Spring Boot 3.x microservice powering E-Commerce Inventory domain logic.
   - `subscription-service/`: Spring Boot 3.x microservice with embedded Apache Flink runner for SaaS Subscription Billing lifecycle processing.
   - `ops-dashboard/`: React single-page application utilizing GraphQL queries and WebSockets.
   - `lessons/`: Markdown documents (`01-java-backend.md` through `18-mock-drill.md`) containing full interview curriculum notes.

2. **Data & Storage Layer**:
   - **PostgreSQL**: Primary transactional persistence store for SKU records and inventory balances.
   - **Redis**: Multi-purpose cache and read-model store:
     - Cache-Aside for hot SKU reads (30s TTL).
     - Materialized views sink for Apache Flink state computation.
   - **HikariCP**: Explicit pool sizing (`maximumPoolSize=20`, `minimumIdle=5`, `connectionTimeout=30000ms`).

3. **Messaging & Resilience Pipeline**:
   - **Kafka**: Multi-partition topic `inventory.stock-changes` for high-throughput event fan-out.
   - **RabbitMQ**: AMQP exchange `critical.sku.exchange` with direct binding for `stock-zero` routing.
   - **Resilience4j**: Circuit breaker and retry backoff policies (initial delay 500ms, multiplier 2.0, max retries 3, randomized jitter 0.5).
   - **Spring `@Scheduled`**: Scheduled reconciliation cron execution for data auditing.

4. **Stream Processing Topology**:
   - **Apache Flink**: Stateful `KeyedProcessFunction` maintaining state machine transitions:
     - Input stream: `billing.events` (Kafka).
     - State storage: Flink RocksDB state backend with checkpointing enabled.
     - Sink: Redis `HMSET` / Key-Value store updating subscription read models.

5. **Observability Stack**:
   - **OpenTelemetry SDK**: W3C trace context propagation across HTTP headers and Kafka record headers.
   - **Micrometer + Prometheus**: Exporting `http_server_requests_seconds`, `kafka_consumer_records_lag`, and `dlq_messages_total`.
   - **Grafana**: Pre-configured JSON dashboards provisioned automatically via Docker Compose.

---

## Testing Decisions

### What Makes a Good Test
- Tests must validate external behavioral contracts (HTTP responses, event delivery outputs, cache updates, database mutations) rather than internal Spring bean wiring or private class methods.

### Modules & Seams Tested
1. **Primary Seam — Application Integration Testing Seam**:
   - Spring Boot Integration / API & Event Seam (`@SpringBootTest`, `@AutoConfigureMockMvc`, `Testcontainers` for PostgreSQL, Redis, Kafka, and RabbitMQ).
   - Verifies HTTP API contracts (`/api/v1/inventory/...`, GraphQL endpoints), event publishing/consumption flows, DLQ routing, retry backoff behaviors, and database/cache state transitions directly from external triggers.
2. **Stream Processing Seam**:
   - Flink `MiniClusterWithClientResource` Seam: Executes Apache Flink state machine topologies locally with test input streams and validates output state emitted to Redis sinks.
3. **Frontend Seam**:
   - React Component / Mock GraphQL API Seam: Tests the `ops-dashboard` UI against mock GraphQL queries and WebSocket subscription streams.

### Prior Art & Conventions
- JUnit 5 + `@SpringBootTest` + `Testcontainers`.
- MockMvc / RestAssured for REST endpoint assertions.
- Flink Testing Utilities (`StreamExecutionEnvironment` harness).

---

## Out of Scope

- Multi-region active-active database replication.
- Production cloud Kubernetes cluster provisioning (only Helm templates, ArgoCD manifests, and Docker Compose local clusters are included).
- Live payment gateway integration (billing lifecycle events are generated synthetically via simulation scripts).

---

## Further Notes

- The project serves a dual purpose: a production-grade code reference and a step-by-step interview preparation guide targeting backend engineering roles.
