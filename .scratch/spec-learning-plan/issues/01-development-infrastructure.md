# 01 — Development Infrastructure & Microservice Monorepo Skeleton

**What to build:** A containerized local development environment powered by Docker Compose (PostgreSQL, Redis, Kafka, RabbitMQ) and the monorepo directory layout for `inventory-service` (Spring Boot 3), `subscription-service` (Spring Boot 3), `ops-dashboard` (React), and `lessons/`, complete with base project skeletons and automated health-check integration tests verifying container connectivity.

**Blocked by:** None — can start immediately.

**Status:** ready-for-agent

- [ ] Docker Compose environment provisions PostgreSQL, Redis, Apache Kafka, and RabbitMQ with healthy container status.
- [ ] Root monorepo directory structure established with `inventory-service/`, `subscription-service/`, `ops-dashboard/`, and `lessons/`.
- [ ] Spring Boot 3 skeleton applications compile and start with health endpoints accessible.
- [ ] Integration tests verify database, Redis, Kafka, and RabbitMQ container connectivity.
