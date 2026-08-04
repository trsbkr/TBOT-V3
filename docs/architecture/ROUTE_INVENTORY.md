# Route Inventory

This document defines the logical frontend routes for the V3 Dashboard. Every route is mapped to a specific layout and primary role owner.

| Route | Page | Layout | Primary Role | Purpose | Key ADR Reference |
|---|---|---|---|---|---|
| `/` | Dashboard | AppLayout | OPERATOR | Global operational overview, safety ceiling, and runtime status. | ADR-003, ADR-009 |
| `/signals` | Signal Monitor | AppLayout | VIEWER | Multi-timeframe signal observation and market context. | ADR-004 |
| `/recommendations` | Trade Recommendations | AppLayout | OPERATOR | Qualified trade opportunities awaiting execution or confirmation. | ADR-005, ADR-009 |
| `/execution` | Execution Queue | AppLayout | OPERATOR | Pending, confirmed, and submitted execution lifecycle tracking. | ADR-005 |
| `/positions` | Live Positions | AppLayout | OPERATOR | Open trade monitoring and active position management. | ADR-008 |
| `/journal` | Trade Journal | AppLayout | ANALYST | Historical qualified trade records, reasoning, and outcomes. | ADR-009 |
| `/analytics` | Analytics | AppLayout | ANALYST | Performance, expectancy, drawdown, and shadow vs. live comparison. | ADR-005 |
| `/strategy` | Strategy Configuration | AppLayout | ADMIN | Strategy parameters, filters, and lot sizing modes. | ADR-002, ADR-004 |
| `/risk` | Risk Governance | AppLayout | ADMIN | Limits, exposure, safety controls, and circuit breaker overrides. | ADR-003 |
| `/shadow` | Shadow Trading | AppLayout | ANALYST | Simulated trade performance and continuous validation logs. | ADR-005, ADR-009 |
| `/runtime` | Runtime Monitoring | AppLayout | VIEWER | Engine, bridge, queue, and heartbeat health metrics. | ADR-001, ADR-008 |
| `/audit` | Audit & Events | AppLayout | ADMIN | System events, credential updates, and operational audit trail. | ADR-006 |
| `/settings` | System Settings | AppLayout | ADMIN | Non-strategy configuration (e.g., instance naming, UI preferences). | ADR-006 |
| `/admin/users` | User Administration | AdminLayout | ADMIN | Access control and role assignment. | N/A |
| `/admin/system` | System Administration | AdminLayout | ADMIN | Maintenance, emergency overrides, and operational controls. | ADR-003 |
| `/help` | Help & Reference | PublicLayout | VIEWER | Documentation access and system guides. | N/A |