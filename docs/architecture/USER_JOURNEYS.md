# User Journeys

These step-by-step flows define the primary operational interactions within the V3 Dashboard.

## 1. Monitor Market Conditions
Dashboard → Signal Monitor → Review multi-timeframe signal cards → Observe market context and trend indicators.

## 2. Review Qualified Recommendation
Signal Monitor → Trade Recommendations → Select pending recommendation → Review Qualification Summary (Confidence Score, Expected Move, Risk Assessment, Qualification Reason).

## 3. Approve Recommendation (OPERATOR_CONFIRMATION Mode)
Trade Recommendations → Review Recommendation Package → Click "Approve Execution" → System transitions state to CONFIRMED → Execution Queue.

## 4. Observe Execution Lifecycle
Execution Queue → Monitor trade state transitions (CONFIRMED → SUBMITTED → FILLED) → Observe bridge and MT5 EA acknowledgement logs.

## 5. Monitor Open Position
Execution Queue → Live Positions → View active trade details (Entry, SL, TP, current P&L) → Monitor real-time price action against trade parameters.

## 6. Review Closed Trade Journal Entry
Live Positions → Trade Journal → Select closed trade → Review full audit trail (Entry/Exit rationale, Recovery/Circuit Breaker state at time of trade, loss category, market regime snapshot).

## 7. Investigate Runtime Alert
Dashboard (Topbar Alert) → Runtime Monitoring → Identify degraded component (e.g., Bridge Latency) → Review heartbeat logs and queue health metrics.

## 8. Respond to Circuit Breaker Halt
Dashboard (Red Status Indicator) → Runtime Monitoring → Confirm Category A or Category B trigger → Navigate to Risk Governance → Acknowledge halt → Initiate recovery procedures.