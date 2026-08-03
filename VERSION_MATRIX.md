
# Version Compatibility Matrix

This document records compatibility between core system components to support future deployments and rollback analysis.

| Component | Current Version | Minimum Compatible Version | Notes |

|-----------|-----------------|----------------------------|-------|

| Architecture | V3.1.1 | V3.1.1 | Post-Synchronization Master Baseline |

| API Contract | 1.0.0 | 1.0.0 | OpenAPI v3.1 |

| Runtime Contracts | 1.0.0 | 1.0.0 | Event/Command schemas |

| Database Schema | 1.0.0 | 1.0.0 | Drizzle migrations (incl. Trade Journal Layer extension) |

| Strategy Engine | 1.0.0 | 1.0.0 | Python runtime — canonical (ADR-001, ADR-008); includes Shadow Trading Engine & Trade Qualification Engine (ADR-009) |

| Execution Engine | 1.0.0 | 1.0.0 | MQL5 EA — execution-only |

| Bridge Service | 1.0.0 | 1.0.0 | Node.js runtime |

| Dashboard | 1.0.0 | 1.0.0 | React web client |

**Architecture Decision Records in effect:** ADR-001 through ADR-009 (see `docs/adr/`).

