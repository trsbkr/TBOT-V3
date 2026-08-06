# Table Schema Specification (Stage 6)
**Status:** ⏳ In Progress  
**Authority:** MAIN DEV Unified Methodology + ADR-003/004/005/007/008/009  

## Governance Rules
- All tables: `snake_case`, plural nouns
- All columns: `snake_case`
- Primary keys: `id` (UUID)
- Foreign keys: `{parent}_id`
- Timestamps: `created_at`, `updated_at`, plus domain-specific
- All enum columns: UPPERCASE values matching Stage 5 contracts exactly

---

## 1. `bot_instances`
Represents each deployed bot runtime (V3 deploys one; architecture supports many per ADR-006).
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | Instance identifier |
| `name` | varchar(128) | NOT NULL, UNIQUE | Human-readable instance name |
| `symbol` | varchar(32) | NOT NULL | e.g. `XAUUSDm` |
| `broker_adapter` | varchar(64) | NOT NULL | e.g. `MT5` |
| `status` | RuntimeState enum | NOT NULL, DEFAULT `STOPPED` | STOPPED / STARTING / RUNNING / DEGRADED / HALTED |
| `execution_mode` | ExecutionMode enum | NOT NULL, DEFAULT `SHADOW` | SHADOW / RECOMMENDATION / SEMI_AUTO / AUTO |
| `strategy_version` | varchar(64) | NOT NULL | Active strategy config version |
| `created_at` | timestamptz | NOT NULL, DEFAULT now() | |
| `updated_at` | timestamptz | NOT NULL | |

---

## 2. `bot_state`
Persistent operational heartbeat of the bot. Stores all counters required by Recovery Authorization, Circuit Breaker, and Daily Safety Ceiling.
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id, UNIQUE | 1:1 with instance |
| `runtime_state` | RuntimeState enum | NOT NULL | |
| `execution_mode` | ExecutionMode enum | NOT NULL | |
| `circuit_breaker_state` | CircuitBreakerState enum | NOT NULL, DEFAULT `NORMAL` | NORMAL / HALTED |
| `circuit_breaker_category` | LossCategory enum | NULLABLE | STRATEGY_FAILURE / SYSTEM_FAILURE / NULL; present only when circuit_breaker_state = HALTED |
| `recovery_authorization_active` | boolean | NOT NULL, DEFAULT false | **Canonical addition** |
| `strategy_failure_count_today` | integer | NOT NULL, DEFAULT 0 | **Canonical addition** — Category A counter |
| `daily_live_trade_count` | integer | NOT NULL, DEFAULT 0 | Daily Safety Ceiling counter |
| `recovery_trades_authorized` | integer | NOT NULL, DEFAULT 0 | |
| `recovery_trades_executed` | integer | NOT NULL, DEFAULT 0 | |
| `heartbeat_at` | timestamptz | NOT NULL | Last heartbeat timestamp |
| `uptime_seconds` | bigint | NOT NULL, DEFAULT 0 | |
| `health_status` | varchar(64) | NOT NULL, DEFAULT `HEALTHY` | |
| `session_start_date` | date | NOT NULL | Resets daily counters on new session |
| `created_at` | timestamptz | NOT NULL | |
| `updated_at` | timestamptz | NOT NULL | |

---

## 3. `strategy_config`
Per-instance strategy parameters. No hidden configuration (per Part 2 §5.7).
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `version` | varchar(64) | NOT NULL | Immutable per row |
| `lot_sizing_mode` | varchar(32) | NOT NULL | FIXED / DYNAMIC / CUSTOM (ADR-002) |
| `fixed_lot_size` | numeric(10,2) | NULLABLE | |
| `risk_per_trade_percent` | numeric(5,2) | NULLABLE | Default 0.5 |
| `live_qualification_threshold` | integer | NOT NULL, DEFAULT 85 | **Canonical** |
| `shadow_threshold` | integer | NOT NULL, DEFAULT 60 | **Canonical** |
| `min_expected_move_pips` | numeric(8,2) | NOT NULL, DEFAULT 50.0 | **Canonical** |
| `max_expected_move_pips` | numeric(8,2) | NOT NULL, DEFAULT 100.0 | **Canonical** |
| `daily_safety_ceiling` | integer | NOT NULL, DEFAULT 5 | **Canonical** |
| `recovery_enabled` | boolean | NOT NULL, DEFAULT true | **Canonical** |
| `recovery_loss_trigger` | integer | NOT NULL, DEFAULT 2 | Fixed per ADR-003 |
| `circuit_breaker_enabled` | boolean | NOT NULL, DEFAULT true | |
| `semi_auto_timeout_seconds` | integer | NULLABLE | For SEMI_AUTO mode |
| `filter_rsi_reversal` | boolean | NOT NULL, DEFAULT true | ADR-004 |
| `filter_trend_confirmation` | boolean | NOT NULL, DEFAULT true | ADR-004 |
| `filter_sideways_detection` | boolean | NOT NULL, DEFAULT true | ADR-004 |
| `filter_volume_confirmation` | boolean | NOT NULL, DEFAULT true | ADR-004 |
| `filter_support_resistance` | boolean | NOT NULL, DEFAULT false | ADR-004 |
| `filter_break_of_structure` | boolean | NOT NULL, DEFAULT false | ADR-004 |
| `filter_market_structure` | boolean | NOT NULL, DEFAULT false | ADR-004 |
| `is_active` | boolean | NOT NULL, DEFAULT false | Only one active config per instance |
| `created_at` | timestamptz | NOT NULL | |
| `updated_at` | timestamptz | NOT NULL | |

---

## 4. `risk_config`
Per-instance risk limits.
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `max_daily_loss` | numeric(14,2) | NOT NULL | |
| `max_open_positions` | integer | NOT NULL | |
| `max_exposure_percent` | numeric(5,2) | NOT NULL | |
| `max_spread_pips` | numeric(8,2) | NOT NULL | |
| `is_active` | boolean | NOT NULL, DEFAULT false | |
| `created_at` | timestamptz | NOT NULL | |
| `updated_at` | timestamptz | NOT NULL | |

---

## 5. `qualifications`
Every signal evaluation that reaches the Trade Qualification Engine (ADR-009).
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `signal_id` | uuid | NULLABLE | Optional link to originating signal |
| `symbol` | varchar(32) | NOT NULL | |
| `direction` | TradeDirection enum | NOT NULL | BUY / SELL |
| `confidence_score` | integer | NOT NULL, CHECK 0-100 | **Canonical addition** — ADR-004 output |
| `expected_move_pips` | numeric(8,2) | NOT NULL | **Canonical addition** |
| `risk_score` | varchar(16) | NOT NULL | LOW / MEDIUM / HIGH |
| `decision` | TradeDecision enum | NOT NULL | IGNORE / SHADOW / RECOMMEND / LIVE / REJECTED / EXPIRED |
| `qualification_reason` | text | NOT NULL | **Canonical addition** — human-readable |
| `evaluated_at` | timestamptz | NOT NULL | |
| `created_at` | timestamptz | NOT NULL | |

---

## 6. `recommendations`
Qualified trade opportunities presented to the operator or auto-submitted.
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `qualification_id` | uuid | FK → qualifications.id | |
| `symbol` | varchar(32) | NOT NULL | |
| `direction` | TradeDirection enum | NOT NULL | |
| `entry_price` | numeric(14,5) | NOT NULL | |
| `stop_loss` | numeric(14,5) | NOT NULL | |
| `take_profit` | numeric(14,5) | NOT NULL | |
| `position_size_lots` | numeric(10,2) | NOT NULL | |
| `confidence_score` | integer | NOT NULL | |
| `expected_move_pips` | numeric(8,2) | NOT NULL | |
| `risk_score` | varchar(16) | NOT NULL | |
| `qualification_reason` | text | NOT NULL | |
| `status` | RecommendationStatus enum | NOT NULL, DEFAULT `PENDING` | PENDING / APPROVED / REJECTED / EXPIRED / EXECUTED |
| `execution_mode` | ExecutionMode enum | NOT NULL | Mode at time of creation |
| `operator_notes` | text | NULLABLE | |
| `approved_at` | timestamptz | NULLABLE | |
| `rejected_at` | timestamptz | NULLABLE | |
| `expired_at` | timestamptz | NULLABLE | |
| `executed_at` | timestamptz | NULLABLE | |
| `created_at` | timestamptz | NOT NULL | |
| `updated_at` | timestamptz | NOT NULL | |

---

## 7. `trades`
Core trade ledger — both Shadow and Live.
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `recommendation_id` | uuid | FK → recommendations.id, NULLABLE | NULL for pure shadow signals |
| `broker_ticket` | varchar(64) | UNIQUE, NULLABLE | NULL for shadow trades |
| `trade_type` | TradeType enum | NOT NULL | **Canonical addition** — SHADOW / LIVE |
| `execution_mode` | ExecutionMode enum | NOT NULL | Mode at time of execution |
| `symbol` | varchar(32) | NOT NULL | |
| `direction` | TradeDirection enum | NOT NULL | |
| `volume_lots` | numeric(10,2) | NOT NULL | |
| `entry_price` | numeric(14,5) | NOT NULL | |
| `exit_price` | numeric(14,5) | NULLABLE | |
| `stop_loss` | numeric(14,5) | NOT NULL | |
| `take_profit` | numeric(14,5) | NOT NULL | |
| `commission` | numeric(14,2) | NULLABLE | |
| `swap` | numeric(14,2) | NULLABLE | |
| `gross_pnl` | numeric(14,2) | NULLABLE | |
| `net_pnl` | numeric(14,2) | NULLABLE | |
| `slippage_pips` | numeric(8,2) | NULLABLE | |
| `opened_at` | timestamptz | NOT NULL | |
| `closed_at` | timestamptz | NULLABLE | |
| `close_reason` | varchar(64) | NULLABLE | TP / SL / MANUAL / EMERGENCY / etc. |
| `status` | varchar(32) | NOT NULL | OPEN / CLOSED / CANCELLED |
| `created_at` | timestamptz | NOT NULL | |
| `updated_at` | timestamptz | NOT NULL | |

---

## 8. `trade_journal`
**Trade Journal Layer** (ADR-009, Part 2 §5.6.1) — recording-only audit extension.
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `trade_id` | uuid | FK → trades.id, UNIQUE | 1:1 with trade |
| `confidence_score` | integer | NOT NULL | **Canonical addition** |
| `confidence_breakdown` | jsonb | NULLABLE | Weighted component breakdown |
| `expected_move_pips` | numeric(8,2) | NOT NULL | **Canonical addition** — projected |
| `actual_move_pips` | numeric(8,2) | NULLABLE | Realized move |
| `risk_score` | varchar(16) | NOT NULL | |
| `decision` | TradeDecision enum | NOT NULL | |
| `qualification_reason` | text | NOT NULL | **Canonical addition** |
| `execution_mode` | ExecutionMode enum | NOT NULL | |
| `operator_identity` | varchar(128) | NULLABLE | Reserved for future multi-user |
| `operator_approval_at` | timestamptz | NULLABLE | |
| `entry_rationale` | text | NULLABLE | |
| `exit_rationale` | text | NULLABLE | |
| `recovery_state_at_trade` | RecoveryState enum | NOT NULL | Snapshot at trade time |
| `circuit_breaker_state_at_trade` | CircuitBreakerState enum | NOT NULL | Snapshot at trade time |
| `loss_category` | LossCategory enum | NULLABLE | **Canonical addition** — STRATEGY_FAILURE / SYSTEM_FAILURE / NULL |
| `market_regime` | varchar(32) | NULLABLE | BULLISH / BEARISH / SIDEWAYS |
| `atr_at_entry` | numeric(10,4) | NULLABLE | |
| `spread_at_entry` | numeric(8,2) | NULLABLE | |
| `slippage_at_entry` | numeric(8,2) | NULLABLE | |
| `strategy_version` | varchar(64) | NOT NULL | Config snapshot reference |
| `created_at` | timestamptz | NOT NULL | |

---

## 9. `execution_authorizations`
Audit trail for every execution authorization decision.
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `recommendation_id` | uuid | FK → recommendations.id | |
| `execution_mode` | ExecutionMode enum | NOT NULL | |
| `authorization_source` | varchar(32) | NOT NULL | AUTO / OPERATOR |
| `operator_identity` | varchar(128) | NULLABLE | |
| `authorized_at` | timestamptz | NOT NULL | |
| `decision` | varchar(32) | NOT NULL | APPROVED / REJECTED / EXPIRED |
| `notes` | text | NULLABLE | |
| `created_at` | timestamptz | NOT NULL | |

---

## 10. `audit_events`
Immutable audit trail for privileged operations (Part 4 §12.4).
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id, NULLABLE | |
| `correlation_id` | uuid | NOT NULL | Cross-system traceability |
| `event_type` | varchar(64) | NOT NULL | |
| `operator_identity` | varchar(128) | NULLABLE | |
| `subsystem` | varchar(64) | NOT NULL | |
| `action` | varchar(128) | NOT NULL | |
| `outcome` | varchar(32) | NOT NULL | SUCCESS / FAILURE |
| `metadata` | jsonb | NULLABLE | |
| `occurred_at` | timestamptz | NOT NULL | |
| `created_at` | timestamptz | NOT NULL | |

---

## 11. `runtime_logs`
Operational logs (informational, warnings, execution, bridge, failures, recovery).
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `correlation_id` | uuid | NULLABLE | |
| `severity` | varchar(16) | NOT NULL | INFO / WARNING / ERROR / CRITICAL |
| `component` | varchar(64) | NOT NULL | |
| `event_type` | varchar(64) | NOT NULL | |
| `message` | text | NOT NULL | |
| `metadata` | jsonb | NULLABLE | |
| `occurred_at` | timestamptz | NOT NULL | |
| `created_at` | timestamptz | NOT NULL | |

---

## 12. `exchange_credentials`
Encrypted broker credentials (Part 4 §12.2).
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `broker_name` | varchar(64) | NOT NULL | |
| `account_number` | varchar(64) | NOT NULL | |
| `server` | varchar(64) | NOT NULL | |
| `encrypted_payload` | bytea | NOT NULL | AES-256-GCM ciphertext |
| `encryption_iv` | bytea | NOT NULL | Unique IV per record |
| `encryption_key_version` | integer | NOT NULL | Key rotation support |
| `is_active` | boolean | NOT NULL, DEFAULT false | |
| `created_at` | timestamptz | NOT NULL | |
| `updated_at` | timestamptz | NOT NULL | |

**Note:** Plaintext credentials are **prohibited**. The encryption key (`CREDENTIALS_ENCRYPTION_KEY`) is supplied via environment variable and never stored alongside the ciphertext.

---

## 13. `backtest_results`
| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | uuid | PK | |
| `bot_instance_id` | uuid | FK → bot_instances.id | |
| `strategy_version` | varchar(64) | NOT NULL | |
| `parameters` | jsonb | NOT NULL | |
| `start_date` | date | NOT NULL | |
| `end_date` | date | NOT NULL | |
| `total_trades` | integer | NOT NULL | |
| `win_rate_percent` | numeric(5,2) | NOT NULL | |
| `profit_factor` | numeric(8,2) | NOT NULL | |
| `max_drawdown_percent` | numeric(5,2) | NOT NULL | |
| `net_pnl` | numeric(14,2) | NOT NULL | |
| `status` | varchar(32) | NOT NULL | RUNNING / COMPLETED / FAILED |
| `created_at` | timestamptz | NOT NULL | |
| `completed_at` | timestamptz | NULLABLE | |

---

## 14. `market_context` *(Reserved — inactive in V3)*
Reserved for future market structure, liquidity, HTF state, AI extensions. Schema TBD via future ADR.

---
## Freeze Rule
This schema is the authoritative persistence model for V3. Any modification requires an approved ADR.
