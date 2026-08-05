# Validation Schemas — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV

## Principle

All request and response payloads shall be validated against schemas derived from the OpenAPI specification.

## Primary Validation Library

Zod (TypeScript ecosystem)

## Scope

- Request body validation
- Query parameter validation
- Response shape validation (development / test)
- Event payload validation

## Rule

Validation schemas are generated from OpenAPI.
Manual schema drift is prohibited.
