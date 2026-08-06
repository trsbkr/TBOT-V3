# Contract Traceability Matrix — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV  
**Purpose:** Map every public contract element to its architectural source.

---

## Enums

| Contract Element | Architectural Source |
|------------------|----------------------|
| ExecutionMode | Recovered Six Decisions + ADR-005 amendment |
| TradeDecision | ADR-009 |
| CircuitBreakerState | ADR-003 |
| RecoveryState | ADR-003 |
| LossCategory | ADR-003 |
| TradeType | ADR-005 / ADR-009 |
| TradeDirection | ADR-007 |
| RuntimeState | Part 3 §7.8 |
| RecommendationStatus | ADR-005 / ADR-009 |

---

## REST Endpoints

| Endpoint Group | Architectural Source |
|----------------|----------------------|
| /runtime/* | Part 3 §7.8 + Site Map V3 |
| /dashboard/summary | Site Map V3 Dashboard Spec |
| /signals | Site Map V3 + ADR-004 |
| /recommendations/* | Site Map V3 + ADR-005 + ADR-009 |
| /execution/queue | Site Map V3 + ADR-005 |
| /positions/* | Site Map V3 + ADR-008 |
| /journal/* | Site Map V3 + ADR-009 (Trade Journal Layer) |
| /analytics/* | Site Map V3 |
| /strategy | Site Map V3 + ADR-002 + ADR-004 |
| /risk | Site Map V3 + ADR-003 |
| /audit/events | Site Map V3 + Part 4 Chapter 12 |
| /settings | Site Map V3 |
| /system/halt | Site Map V3 + ADR-003 |
| /system/resume | Site Map V3 + ADR-003 |

---

## Runtime Events

| Event | Architectural Source |
|-------|----------------------|
| SignalGenerated | ADR-004 |
| RecommendationCreated | ADR-009 |
| RecommendationApproved / Rejected / Expired | ADR-005 |
| ExecutionSubmitted / ExecutionFilled | ADR-008 |
| PositionOpened / PositionClosed | ADR-008 |
| RecoveryAuthorizationActivated / Cleared | ADR-003 |
| CircuitBreakerTriggered / Cleared | ADR-003 |
| RuntimeHeartbeat / Degraded / Recovered | Part 3 §7.8 |
| ExecutionModeChanged | Recovered Six Decisions |

---

## Bridge Messages

| Message Direction | Architectural Source |
|-------------------|----------------------|
| Python → Bridge commands | ADR-001 + ADR-008 |
| Bridge → Python events | ADR-001 + ADR-008 + Part 3 §7.8 |

---

## Explicitly Out of Scope (V3)

| Item | Reason |
|------|--------|
| /admin/users | Future multi-user RBAC |
| /webhooks/tradingview | Future extension |
| Multi-user roles | Future ADR |

---

## Freeze Rule

This matrix is the authoritative mapping for Stage 5 audits.
Any contract element without a row in this matrix is invalid.

### Additional Contract Rules
| Contract Element | Architectural Source |
|---|---|
| RECOMMENDATION shadow persistence rule | ADR-005 + ADR-009 + Stage 5 gap-fix clarification |
