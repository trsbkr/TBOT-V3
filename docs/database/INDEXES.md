# Index Strategy — Stage 6
**Status:** Frozen (Conceptual)  
**Authority:** MAIN DEV Unified Methodology  

## Unique Indexes
| Table | Index Name | Column(s) |
|-------|------------|-----------|
| `bot_instances` | `uq_bot_instances_name` | `name` |
| `bot_state` | `uq_bot_state_instance` | `bot_instance_id` |
| `trade_journal` | `uq_trade_journal_trade` | `trade_id` |
| `trades` | `uq_trades_broker_ticket` | `broker_ticket` (partial: WHERE broker_ticket IS NOT NULL) |
| `strategy_config` | `uq_strategy_config_active` | `(bot_instance_id)` WHERE `is_active = true` |
| `risk_config` | `uq_risk_config_active` | `(bot_instance_id)` WHERE `is_active = true` |

## Operational Indexes
| Table | Index Name | Column(s) | Rationale |
|-------|------------|-----------|-----------|
| `trades` | `ix_trades_symbol_opened` | `(symbol, opened_at)` | Time-series trade queries |
| `trades` | `ix_trades_type_opened` | `(trade_type, opened_at)` | Shadow vs. Live analytics |
| `trades` | `ix_trades_execution_mode` | `(execution_mode, opened_at)` | **RECOMMENDATION-mode shadow filtering** |
| `trades` | `ix_trades_instance_status` | `(bot_instance_id, status)` | Open-position queries |
| `qualifications` | `ix_qualifications_instance_evaluated` | `(bot_instance_id, evaluated_at)` | Signal evaluation history |
| `recommendations` | `ix_recommendations_status` | `(status, created_at)` | Pending recommendations list |
| `recommendations` | `ix_recommendations_instance` | `(bot_instance_id, created_at)` | Instance-scoped queries |
| `bot_state` | `ix_bot_state_instance` | `(bot_instance_id)` | Fast state lookup |
| `audit_events` | `ix_audit_correlation` | `(correlation_id)` | Cross-system traceability |
| `audit_events` | `ix_audit_event_type` | `(event_type, occurred_at)` | Audit filtering |
| `runtime_logs` | `ix_logs_severity_occurred` | `(severity, occurred_at)` | Log filtering |
| `runtime_logs` | `ix_logs_instance` | `(bot_instance_id, occurred_at)` | Instance-scoped logs |
| `exchange_credentials` | `ix_credentials_instance` | `(bot_instance_id)` | |
| `backtest_results` | `ix_backtest_instance` | `(bot_instance_id, created_at)` | |
