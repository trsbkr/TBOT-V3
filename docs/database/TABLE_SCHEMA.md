# Table Schema Specification (Stage 6)
**Status:** ⏳ In Progress (To be populated in Commit 2)  
**Authority:** MAIN DEV Unified Methodology + ADR-003/004/005/007/008/009  

## Governance Rules
- All tables: `snake_case`, plural nouns
- All columns: `snake_case`
- Primary keys: `id` (UUID)
- Foreign keys: `{parent}_id`
- Timestamps: `created_at`, `updated_at`, plus domain-specific
- All enum columns: UPPERCASE values matching Stage 5 contracts exactly

*(Detailed column specifications for all 14 canonical tables will be populated in Commit 2)*
