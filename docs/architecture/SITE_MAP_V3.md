# Site Map V3 (Master Index)

**Status:** ✅ Complete  
**Authority:** MAIN DEV Stage 4 Directive  

## Overview
This document serves as the master index for the V3 Dashboard information architecture. It defines the conceptual pages, routes, and layouts without specifying API contracts or database schemas.

## Document Index
- [Route Inventory](./ROUTE_INVENTORY.md)
- [Navigation Map](./NAVIGATION_MAP.md)
- [Layout Hierarchy](./LAYOUT_HIERARCHY.md)
- [Permission Matrix](./PERMISSION_MATRIX.md)
- [User Journeys](./USER_JOURNEYS.md)
- [Admin Journeys](./ADMIN_JOURNEYS.md)

## Dashboard Specification (Route: `/`)

The Dashboard provides a high-density, real-time overview of the system's operational state, strictly aligned with the V3 architecture.

### 1. Global Status Row
- Runtime Status (Strategy Engine, Bridge, MT5 EA health)
- Execution Mode (AUTO / OPERATOR_CONFIRMATION)
- Circuit Breaker Status (NORMAL / WARNING / HALTED)
- Recovery Authorization Status (INACTIVE / ACTIVE)
- Daily Safety Ceiling Usage (e.g., "3/5 Live Trades Used")

### 2. Recommendation Snapshot
- Latest qualified trade opportunity
- Composite Confidence Score (ADR-004)
- Expected Move Projection
- Risk Assessment Score
- Qualification Reason (Brief summary)

### 3. Portfolio Snapshot
- Open live positions count
- Unrealized Session P&L
- Realized Session P&L
- Exposure utilization percentage

### 4. Runtime Snapshot
- Strategy Engine heartbeat
- Execution Engine status
- Bridge Runtime latency
- MT5 Connector state
- Queue health (pending commands)

### 5. Recent Events
- Last 20 operational events (Signals generated, Qualifications passed, Executions submitted, Circuit Breaker triggers).