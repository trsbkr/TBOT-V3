# Public Enum Freeze — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV  
**Source:** ADR-007 + Recovered Six Decisions + Stage 4 Site Map V3

All public enumerations in V3 shall be uppercase.  
Internal implementation may transform casing where required; the public contract representation remains uppercase.

---

## 1. ExecutionMode

Controlled by the single authenticated operator.

| Value | Description |
|-------|-------------|
| `SHADOW` | No live execution. Strategy runs continuously; all trades remain simulated. |
| `RECOMMENDATION` | Bot generates recommendation package; operator executes manually outside the bot. |
| `SEMI_AUTO` | Bot recommends; countdown starts; operator may cancel; otherwise execution occurs automatically. |
| `AUTO` | Bot qualifies and executes trades automatically without operator intervention. |

---

## 2. TradeDecision

Output of the Trade Decision Engine (ADR-009).

| Value | Description |
|-------|-------------|
| `IGNORE` | Signal does not meet qualification thresholds. |
| `SHADOW` | Signal is recorded as a shadow trade only. |
| `RECOMMEND` | Signal is presented to the operator for approval. |
| `LIVE` | Signal is authorized for live execution (subject to execution mode). |

---

## 3. CircuitBreakerState

| Value | Description |
|-------|-------------|
| `NORMAL` | System is operating normally. |
| `HALTED` | Emergency halt is active. |

---

## 4. RecoveryState

| Value | Description |
|-------|-------------|
| `INACTIVE` | Recovery Authorization is not active. |
| `ACTIVE` | Recovery Authorization is active. |

---

## 5. LossCategory

| Value | Description |
|-------|-------------|
| `STRATEGY_FAILURE` | Category A — validated qualified live trade failure. |
| `SYSTEM_FAILURE` | Category B — operational / infrastructure failure. |

---

## 6. TradeType

| Value | Description |
|-------|-------------|
| `SHADOW` | Simulated trade (does not affect account balance). |
| `LIVE` | Real capital trade. |

---

## 7. TradeDirection

| Value | Description |
|-------|-------------|
| `BUY` | Long position. |
| `SELL` | Short position. |

---

## 8. RuntimeState

| Value | Description |
|-------|-------------|
| `STOPPED` | Runtime is stopped. |
| `STARTING` | Runtime is initializing. |
| `RUNNING` | Runtime is active. |
| `DEGRADED` | Runtime is operating with reduced capability. |
| `HALTED` | Runtime is halted by Circuit Breaker. |

---

## 9. RecommendationStatus

| Value | Description |
|-------|-------------|
| `PENDING` | Awaiting operator decision. |
| `APPROVED` | Operator approved the recommendation. |
| `REJECTED` | Operator rejected the recommendation. |
| `EXPIRED` | Recommendation timed out. |
| `EXECUTED` | Recommendation was submitted for execution. |

---

## Freeze Rule

These enum values are now part of the V3 public contract.  
Any change requires a new approved ADR.
