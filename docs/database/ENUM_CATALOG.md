# Enum Catalog — Stage 6
**Status:** Frozen (Conceptual)  
**Authority:** MAIN DEV Unified Methodology + ADR-007  
**Rule:** All database-facing enum values must remain **UPPERCASE** and match Stage 5 contracts exactly. No database enum may diverge from the Stage 5 contract values.

| Enum | Values |
|------|--------|
| `ExecutionMode` | SHADOW, RECOMMENDATION, SEMI_AUTO, AUTO |
| `TradeDecision` | IGNORE, SHADOW, RECOMMEND, LIVE, REJECTED, EXPIRED |
| `RecommendationStatus` | PENDING, APPROVED, REJECTED, EXPIRED, EXECUTED |
| `TradeType` | SHADOW, LIVE |
| `TradeDirection` | BUY, SELL |
| `RuntimeState` | STOPPED, STARTING, RUNNING, DEGRADED, HALTED |
| `CircuitBreakerState` | NORMAL, HALTED |
| `RecoveryState` | INACTIVE, ACTIVE |
| `LossCategory` | STRATEGY_FAILURE, SYSTEM_FAILURE |
| `RiskScoreLabel` | LOW, MEDIUM, HIGH |

**Notes:**
- `circuit_breaker_category` on runtime status uses `LossCategory` values or NULL when not halted.
- Internal code may transform casing; persisted/public representation remains UPPERCASE.
