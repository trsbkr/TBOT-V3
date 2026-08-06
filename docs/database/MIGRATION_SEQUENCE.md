# Conceptual Migration Sequence — Stage 6
**Status:** Frozen (Conceptual)  
**Authority:** MAIN DEV Unified Methodology  
**Rule:** Order only — no executable migration files in Stage 6. Each step must preserve referential order (parents before children).

1. **Core runtime tables**
   - `bot_instances`
   - `bot_state`
2. **Configuration tables**
   - `strategy_config`
   - `risk_config`
3. **Trading tables**
   - `qualifications`
   - `recommendations`
   - `trades`
4. **Journal tables**
   - `trade_journal`
5. **Execution governance**
   - `execution_authorizations`
6. **Audit / log tables**
   - `audit_events`
   - `runtime_logs`
7. **Security tables**
   - `exchange_credentials`
8. **Research tables**
   - `backtest_results`
9. **Reserved (no migration in V3)**
   - `market_context`
