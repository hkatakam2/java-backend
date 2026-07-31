# 06 — Scheduled Inventory Reconciliation Engine

**What to build:** An automated auditing component that runs periodically using Spring `@Scheduled` to compare WMS source-of-truth counts against PostgreSQL inventory balances, automatically correcting event drift and offset gaps while recording audit metrics.

**Blocked by:** 03 — Atomic Stock Reservation API & Cache Invalidation

**Status:** ready-for-agent

- [ ] Spring `@Scheduled` cron job executes hourly inventory reconciliation logic.
- [ ] Reconciliation algorithm compares WMS counts with PostgreSQL inventory balances per SKU/fulfillment center.
- [ ] Detected discrepancies/drift are automatically corrected in PostgreSQL and updated in Redis cache.
- [ ] Reconciliation metrics and drift counts are recorded for observability monitoring.
- [ ] Unit and integration tests verify that deliberate stock drift is detected and corrected cleanly.
