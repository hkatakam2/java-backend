# 07 — SaaS Subscription Billing Flink Stream Processing Topology

**What to build:** An Apache Flink stream processing pipeline within `subscription-service` that consumes `billing.events` from Kafka, maintains stateful customer subscription lifecycle state machine transitions (Active → Churned → Reactivated) using RocksDB, and materializes read models directly into Redis (`HMSET`).

**Blocked by:** 04 — Async Stock Change Kafka Event Pipeline with Tracing

**Status:** ready-for-agent

- [ ] Apache Flink streaming pipeline initializes and consumes `billing.events` Kafka topic.
- [ ] `KeyedProcessFunction` manages subscription state transitions (Active → Churned → Reactivated) using RocksDB state backend with checkpointing.
- [ ] Computed state machine output is materialized directly into Redis key-value/hash structures (`HMSET`).
- [ ] Flink `MiniClusterWithClientResource` tests validate state machine transitions and Redis sink outputs.
