# 08 — Real-Time Warehouse Ops Dashboard (GraphQL, WebSockets & React)

**What to build:** An operational monitoring dashboard with a unified GraphQL endpoint for querying warehouse stock state, a WebSocket subscription stream delivering real-time stock alerts, and a React `ops-dashboard` UI rendering live inventory updates.

**Blocked by:** 
- 03 — Atomic Stock Reservation API & Cache Invalidation
- 05 — RabbitMQ Stock-Zero Guaranteed Delivery, DLQ & Circuit Breakers

**Status:** ready-for-agent

- [ ] GraphQL endpoint in `inventory-service` supports queries for stock levels, SKU health, and fulfillment center filtering.
- [ ] WebSocket subscription channel broadcasts live stock depletion and reservation events.
- [ ] React `ops-dashboard` SPA connects to GraphQL queries and WebSocket subscription stream.
- [ ] Frontend UI component tests verify rendering of live stock updates and alert notifications.
