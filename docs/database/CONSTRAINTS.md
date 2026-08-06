# Constraints — Stage 6
**Status:** ⏳ In Progress  
**Authority:** MAIN DEV Unified Methodology  

## CHECK Constraints
| Table | Column(s) | Constraint | Rationale |
|-------|-----------|------------|-----------|
| `qualifications` | `confidence_score` | BETWEEN 0 AND 100 | ADR-004 score range |
| `trade_journal` | `confidence_score` | BETWEEN 0 AND 100 | Same |
| `strategy_config` | `live_qualification_threshold` | BETWEEN 0 AND 100 | |
| `strategy_config` | `shadow_threshold` | BETWEEN 0 AND 100 | |
| `strategy_config` | `risk_per_trade_percent` | >= 0 | |
| `strategy_config` | `min_expected_move_pips` | >= 0 | |
| `risk_config` | `max_exposure_percent` | BETWEEN 0 AND 100 | |
| `bot_state` | `strategy_failure_count_today` | >= 0 | |
| `bot_state` | `daily_live_trade_count` | >= 0 | |
| `trades` | `volume_lots` | > 0 | |

## NOT NULL Constraints (Frozen Enum Columns)
All enum columns listed in `NAMING_AND_ENUM_CONVENTIONS.md` and `ENUM_CATALOG.md` are NOT NULL.

## UNIQUE Constraints
| Table | Column(s) | Rationale |
|-------|-----------|-----------|
| `bot_instances` | `name` | Instance name uniqueness |
| `bot_state` | `bot_instance_id` | 1:1 with instance |
| `trade_journal` | `trade_id` | 1:1 with trade |
| `trades` | `broker_ticket` | Idempotent broker-side ID (NULLABLE — shadow trades have no ticket) |
| `recommendations` | `(qualification_id, created_at)` | Prevent duplicate recommendations from same qualification |

## Foreign Key Constraints
See `FOREIGN_KEYS.md` for the full FK matrix.
