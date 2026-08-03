# TBOT-V3 — XAUUSDm Institutional Trading Platform

**Architecture Version:** V3.1.1 (Post-Synchronization)
**Status:** 🔒 Architecture Frozen — Stage 3 (Repository Structure) in finalization

## Overview

An institutional-grade automated trading platform for XAUUSDm (Gold/USD), built around a canonical Python strategy engine, an execution-only MQL5 EA, continuous Shadow Trading, per-trade confidence-qualified live execution, layered risk protection (Recovery Authorization + a two-category Emergency Circuit Breaker), and a full audit trail via the Trade Journal Layer.

See [`docs/architecture/`](./docs/architecture) for the full V3 Master Architecture and [`docs/adr/`](./docs/adr) for all nine Architecture Decision Records governing this design.

## Repository Structure

apps/       — deployable applications (api-gateway, web-client, python-strategy, bridge-service, execution, cli)
packages/   — shared libraries (database, api-contract, events, crypto, validation, trade-journal, ...)
docs/       — architecture, ADRs, API/database docs, deployment & security guides
configs/    — environment-specific configuration
tests/      — unit, integration, contract, e2e test suites

## Governing Documents

* [Architecture Decision Records](./docs/adr) — ADR-001 through ADR-009
* [Implementation Status](./IMPLEMENTATION_STATUS.md)
* [Version Matrix](./VERSION_MATRIX.md)
* [Security Policy](./SECURITY.md)
* [Roadmap](./ROADMAP.md)

## Development Workflow

All changes are made via VS Code + Git Bash, on a feature/sync branch, merged to `main` via pull request (squash merge). Direct commits to `main` are not used.

## License

See [`LICENSE`](./LICENSE).
