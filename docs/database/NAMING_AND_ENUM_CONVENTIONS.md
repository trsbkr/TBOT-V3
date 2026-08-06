# Naming and Enum Conventions (Stage 6)
**Status:** ⏳ In Progress  
**Authority:** MAIN DEV Unified Methodology + ADR-007  

## Naming Standards
- **Tables:** `snake_case` (plural nouns, e.g., `trades`, `audit_events`)
- **Columns:** `snake_case`
- **Primary Keys:** `id` (UUID)
- **Foreign Keys:** `{parent}_id` (e.g., `bot_instance_id`)
- **Timestamps:** `created_at`, `updated_at`, plus domain-specific (e.g., `opened_at`, `approved_at`)

## Frozen Enum Policy
All database-facing enum values must remain **UPPERCASE** and match Stage 5 contracts exactly (see `ENUM_CATALOG.md`).
