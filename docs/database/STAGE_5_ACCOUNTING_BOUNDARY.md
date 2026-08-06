# Stage 5 Accounting Boundary Clarification (Stage 6)
**Status:** ⏳ In Progress  
**Authority:** MAIN DEV Unified Methodology  

## RECOMMENDATION Mode Persistence Rule
When `execution_mode = RECOMMENDATION`:
- The recommendation is persisted as a **shadow analytics record**.
- `trade_type = SHADOW`.
- It is explicitly **excluded** from:
  - Category A accounting
  - Recovery Authorization calculations
  - Daily Safety Ceiling calculations
  - Circuit Breaker trigger calculations

Schema design must preserve the ability to filter these records deterministically via `trade_type` and `execution_mode`.
