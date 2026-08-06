# Canonical Additions & Trade Journal Layer (Stage 6)
**Status:** ⏳ In Progress  
**Authority:** MAIN DEV Unified Methodology + ADR-009  

## Mandatory Canonical Fields
- `trade_type` (in `trades`, `trade_journal`)
- `confidence_score` (in `qualifications`, `trade_journal`)
- `expected_move_pips` (in `qualifications`, `trade_journal`)
- `risk_score` (in `qualifications`, `trade_journal`)
- `qualification_reason` (in `qualifications`, `trade_journal`)
- `loss_category` (in `trade_journal`)
- `recovery_authorization_active` (in `bot_state`)
- `strategy_failure_count_today` (in `bot_state`)

## Trade Journal Layer (`trade_journal`)
Authoritative audit extension for every trade (recording-only):
- confidence score, expected move, actual move, risk score
- qualification reason, decision, execution mode
- operator approval metadata
- recovery state & circuit breaker state at trade time
- loss category, market regime context, ATR, spread, slippage
- strategy version snapshot
