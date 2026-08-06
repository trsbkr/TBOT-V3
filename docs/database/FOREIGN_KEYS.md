# Foreign Keys — Stage 6
**Status:** Frozen (Conceptual)  
**Authority:** MAIN DEV Unified Methodology  
**Actions are conceptual (RESTRICT / CASCADE / SET NULL)**

| Child Table | Column | Parent Table | Parent Column | On Delete | On Update |
|-------------|--------|--------------|---------------|-----------|-----------|
| `bot_state` | `bot_instance_id` | `bot_instances` | `id` | CASCADE | CASCADE |
| `strategy_config` | `bot_instance_id` | `bot_instances` | `id` | CASCADE | CASCADE |
| `risk_config` | `bot_instance_id` | `bot_instances` | `id` | CASCADE | CASCADE |
| `qualifications` | `bot_instance_id` | `bot_instances` | `id` | RESTRICT | CASCADE |
| `recommendations` | `bot_instance_id` | `bot_instances` | `id` | RESTRICT | CASCADE |
| `recommendations` | `qualification_id` | `qualifications` | `id` | RESTRICT | CASCADE |
| `trades` | `bot_instance_id` | `bot_instances` | `id` | RESTRICT | CASCADE |
| `trades` | `recommendation_id` | `recommendations` | `id` | SET NULL | CASCADE |
| `trade_journal` | `trade_id` | `trades` | `id` | CASCADE | CASCADE |
| `execution_authorizations` | `bot_instance_id` | `bot_instances` | `id` | RESTRICT | CASCADE |
| `execution_authorizations` | `recommendation_id` | `recommendations` | `id` | RESTRICT | CASCADE |
| `audit_events` | `bot_instance_id` | `bot_instances` | `id` | SET NULL | CASCADE |
| `runtime_logs` | `bot_instance_id` | `bot_instances` | `id` | RESTRICT | CASCADE |
| `exchange_credentials` | `bot_instance_id` | `bot_instances` | `id` | CASCADE | CASCADE |
| `backtest_results` | `bot_instance_id` | `bot_instances` | `id` | RESTRICT | CASCADE |

## Delete Policy Rationale
- **CASCADE** for `bot_state`, `exchange_credentials`: these are owned 1:1 with the instance.
- **RESTRICT** for trading/qualification/audit tables: prevents accidental loss of historical trading data.
- **SET NULL** for `trades.recommendation_id` and `audit_events.bot_instance_id`: preserves audit history even if parent is removed.
