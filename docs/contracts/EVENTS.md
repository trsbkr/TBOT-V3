# Runtime Event Freeze — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV  
**Source:** Part 3 §7.7, ADR-003, ADR-005, ADR-009, Stage 4 Site Map V3

All runtime events listed below are part of the V3 public contract.
No additional events may be introduced without a new approved ADR.

---

## Frozen Event Catalog

| Event Name | Description |
|------------|-------------|
| SignalGenerated | A new signal was produced by the Strategy Engine. |
| RecommendationCreated | Trade Decision Engine produced a RECOMMEND decision. |
| RecommendationApproved | Operator approved a pending recommendation. |
| RecommendationRejected | Operator rejected a pending recommendation. |
| RecommendationExpired | Recommendation timed out without action. |
| ExecutionSubmitted | Order was submitted to the Bridge. |
| ExecutionFilled | Broker confirmed fill. |
| PositionOpened | A live position was opened. |
| PositionClosed | A live position was closed. |
| RecoveryAuthorizationActivated | Recovery Authorization became ACTIVE. |
| RecoveryAuthorizationCleared | Recovery Authorization returned to INACTIVE. |
| CircuitBreakerTriggered | Circuit Breaker entered HALTED state. |
| CircuitBreakerCleared | Circuit Breaker returned to NORMAL state. |
| RuntimeHeartbeat | Periodic health signal from a runtime component. |
| RuntimeDegraded | A runtime component entered degraded state. |
| RuntimeRecovered | A runtime component recovered from degraded state. |
| ExecutionModeChanged | Operator changed the active ExecutionMode. |

---

## Common Event Envelope

Every event shall contain at minimum:

- event_name
- event_id (UUID)
- correlation_id (UUID)
- timestamp (ISO-8601)
- source (component that emitted the event)
- payload (event-specific data)

---

## Freeze Rule

These event names and the common envelope are now part of the V3 public contract.
Any change requires a new approved ADR.

---

## Detailed Payload Examples

### RecommendationCreated

{
  "event_name": "RecommendationCreated",
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "correlation_id": "123e4567-e89b-12d3-a456-426614174000",
  "timestamp": "2026-08-05T14:30:00Z",
  "source": "TradeDecisionEngine",
  "payload": {
    "recommendation_id": "550e8400-e29b-41d4-a716-446655440001",
    "symbol": "XAUUSDm",
    "direction": "BUY",
    "entry_price": 2035.50,
    "stop_loss": 2030.00,
    "take_profit": 2050.00,
    "position_size_lots": 0.05,
    "confidence_score": 88,
    "expected_move_pips": 145.0,
    "risk_score": "LOW",
    "qualification_reason": "RSI Reversal + Trend Confirmation thresholds met."
  }
}

### CircuitBreakerTriggered

{
  "event_name": "CircuitBreakerTriggered",
  "event_id": "550e8400-e29b-41d4-a716-446655440002",
  "correlation_id": "123e4567-e89b-12d3-a456-426614174001",
  "timestamp": "2026-08-05T14:35:00Z",
  "source": "RiskEngine",
  "payload": {
    "state": "HALTED",
    "category": "SYSTEM_FAILURE",
    "trigger_reason": "Bridge timeout exceeding 5000ms threshold.",
    "action_taken": "All new trade execution stopped. Pending orders cancelled."
  }
}
