# 03 — Atomic Stock Reservation API & Cache Invalidation

**What to build:** Atomic inventory reservation endpoint (`POST /api/v1/inventory/{skuId}/reserve`) that decrements stock levels in PostgreSQL while invalidating or updating the Redis cache to maintain read-write consistency during checkout.

**Blocked by:** 02 — Core Inventory Read Path with PostgreSQL Indexing & Redis Cache-Aside

**Status:** ready-for-agent

- [ ] `POST /api/v1/inventory/{skuId}/reserve` endpoint accepts reservation requests and atomically decrements stock in PostgreSQL.
- [ ] Reservation returns HTTP 400/409 error when requested stock exceeds available balance (prevents negative stock).
- [ ] Redis cached stock value is evicted or updated synchronously upon successful reservation.
- [ ] Concurrent integration tests assert no race conditions or over-sell occurrences happen under parallel requests.
