# Database Schema Freeze — Stage 6
**Status:** Draft (Stage 6 in progress)  
**Authority:** MAIN DEV Unified Methodology  
**Architecture Version:** V3.1.1  
**Scope:** Conceptual persistence model only  

## Purpose
Convert the frozen architecture (ADR-001–009), Site Map V3, and Stage 5 public contracts into a frozen database specification.  
This package defines tables, relationships, foreign keys, indexes, constraints, naming rules, enum casing, and a conceptual migration sequence.

## Explicit non-goals
- No executable SQL migration scripts
- No ORM models or repository classes
- No API handlers or business logic
- No multi-user RBAC tables (future scope)
- No TradingView webhook tables (future extension)

## Package contents
| Document | Responsibility |
|----------|----------------|
| README.md | Stage 6 overview and governance |
| TABLE_INVENTORY.md | Canonical tables |
| TABLE_SCHEMA.md | Detailed column specifications |
| ENTITY_RELATIONSHIP_MODEL.md | Ownership and cardinality |
| FOREIGN_KEYS.md | Referential integrity |
| INDEXES.md | Uniqueness and operational indexes |
| CONSTRAINTS.md | NOT NULL, CHECK, UNIQUE |
| MIGRATION_SEQUENCE.md | Ordered conceptual migrations |
| ENUM_CATALOG.md | UPPERCASE enums aligned to Stage 5 |
| NAMING_AND_ENUM_CONVENTIONS.md | snake_case and identity rules |
| CANONICAL_ADDITIONS_AND_JOURNAL.md | Trade Journal Layer and mandatory fields |
| STAGE_5_ACCOUNTING_BOUNDARY.md | RECOMMENDATION → shadow boundary |
| STAGE_6_STATUS.md | Acceptance checklist |

## Governance
Any change after freeze requires an approved ADR and cross-document synchronization.
