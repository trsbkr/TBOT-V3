# SDK Generation Targets — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV

The OpenAPI specification is the single source of truth for client generation.

## Generation Targets

| Target | Purpose |
|--------|---------|
| TypeScript SDK | Frontend and Node services |
| Python Client | Strategy / internal tooling |
| Zod Schemas | Runtime validation (frontend + backend) |
| Frontend API Types | Type-safe React query hooks |
| Backend Request Validators | Server-side input validation |

## Rule

All generated artifacts must be produced from the frozen OpenAPI document.
No hand-written client types may diverge from the OpenAPI source.
