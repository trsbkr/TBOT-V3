# Database Schema Freeze — Stage 6
**Status:** Frozen (Conceptual)  
**Authority:** MAIN DEV Unified Methodology  
**Architecture Version:** V3.1.1  
**Scope:** Conceptual database specification only. No executable SQL, ORM models, or implementation code.

## Purpose
Stage 6 converts the frozen architecture (ADR-001–009) and Stage 5 public contracts into a frozen persistence model. Every runtime concept approved in Stages 2–5 must have an explicit database representation.

## Package Contents
| Document | Purpose |
|----------|---------|
| `TABLE_INVENTORY.md` | Canonical table inventory |
| `TABLE_SCHEMA.md` | Detailed column specifications for all 14 canonical tables |
| `ENTITY_RELATIONSHIP_MODEL.md` | Parent/child and ownership model |
| `FOREIGN_KEYS.md` | Referential integrity rules and delete policies |
| `INDEXES.md` | Query and uniqueness strategy |
| `CONSTRAINTS.md` | NOT NULL, CHECK, UNIQUE rules |
| `MIGRATION_SEQUENCE.md` | Conceptual migration order |
| `ENUM_CATALOG.md` | UPPERCASE public/DB enum values (ADR-007) |
| `NAMING_AND_ENUM_CONVENTIONS.md` | snake_case standards |
| `CANONICAL_ADDITIONS_AND_JOURNAL.md` | Trade Journal Layer & mandatory fields |
| `STAGE_5_ACCOUNTING_BOUNDARY.md` | RECOMMENDATION mode persistence rule |
| `STAGE_6_STATUS.md` | Acceptance checklist and sign-offs |

## Explicit Non-Goals
- No SQL migration scripts
- No ORM models or repository classes
- No API handlers or business logic
- No multi-user RBAC tables (future scope)
- No TradingView webhook tables (future extension)

## Governance
Any change after freeze requires an approved ADR and cross-document synchronization.
