
# Roadmap

## V3 (Current)

* XAUUSDm trading via MT5

* Python canonical strategy engine (ADR-001, ADR-008)

* Continuous Shadow Trading + per-trade Live Qualification (ADR-005, ADR-009)

* Recovery Authorization + two-category Emergency Circuit Breaker (ADR-003)

* Trade Journal Layer (ADR-009)

* Single production bot instance (ADR-006)

## V4 (Future — requires new ADRs)

* Additional trading instruments (EURUSD, GBPUSD, BTCUSD, etc.)

* Additional broker adapters (Exness, HFM, Binance, Bybit — adapter interface already defined)

* Multi-instance concurrent deployment

* WebSocket/SSE real-time transport (event schema is already transport-independent)

* Portfolio-level risk management

* TradingView Webhook integration (reclassified as a Future Signal Provider — not a V3 requirement)

* AI-assisted analytics (explicitly must never bypass documented risk controls or execute trades autonomously without a new approved ADR)

See the V3 Master Architecture, Part 9, Chapter 27 for full detail.

