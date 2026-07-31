# 02 — Core Inventory Read Path with PostgreSQL Indexing & Redis Cache-Aside

**What to build:** High-throughput stock availability query endpoint (`GET /api/v1/inventory/{skuId}`) serving SKU stock levels using PostgreSQL with composite index `(sku_id, fulfillment_center_id)`, tuned HikariCP connection pool parameters, and a Redis cache-aside layer (30-second TTL) for offloading read traffic.

**Blocked by:** 01 — Development Infrastructure & Microservice Monorepo Skeleton

**Status:** ready-for-agent

- [ ] PostgreSQL schema created with SKU inventory table and composite index `(sku_id, fulfillment_center_id)`.
- [ ] HikariCP connection pool configured for high concurrency (`maximumPoolSize=20`, `minimumIdle=5`, `connectionTimeout=30000ms`).
- [ ] `GET /api/v1/inventory/{skuId}` API endpoint returns stock availability for valid SKUs and proper HTTP error status for missing SKUs.
- [ ] Redis cache-aside implementation caches SKU stock read responses with a 30-second TTL.
- [ ] Integration tests verify response contract, cache hit behavior, and database fallback under cache miss.
