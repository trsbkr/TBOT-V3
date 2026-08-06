# Entity Relationship Model (Stage 6)
**Status:** ⏳ In Progress  
**Authority:** MAIN DEV Unified Methodology  

## Runtime Ownership
- `bot_instances` 1 ─── * `trades`
- `bot_instances` 1 ─── 1 `bot_state`
- `bot_instances` 1 ─── * `runtime_logs`

## Qualification Chain
- `qualifications` 1 ─── * `recommendations`
- `recommendations` 1 ─── 0..1 `trades`

## Journal Extension
- `trades` 1 ─── 1 `trade_journal`

## Execution Governance
- `recommendations` 1 ─── * `execution_authorizations`

## Audit Correlation
- `audit_events` stores `correlation_id` linking REST, events, and bridge activity.
