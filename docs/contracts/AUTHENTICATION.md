# Authentication Contract Freeze — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV  
**Source:** Part 4 Chapter 12, Stage 4 PERMISSION_MATRIX.md, Recovered Six Decisions

---

## V3 Security Model

Version 3 implements a **single authenticated operator/admin account**.

- One authenticated operator.
- Full administrative authority.
- No multi-user RBAC is implemented in V3.
- VIEWER / OPERATOR / ANALYST roles are future-scoped only.

---

## Authentication Requirements

1. All protected endpoints require a valid authentication token.
2. Unauthenticated requests receive `401 UNAUTHORIZED`.
3. Authenticated but insufficiently privileged requests receive `403 FORBIDDEN` (reserved for future multi-user support).
4. Session / token expiration must be enforced.
5. Credentials and tokens must never appear in logs, error messages, or API responses.

---

## Credential Handling (from ADR / Part 4)

- Broker credentials are encrypted with AES-256-GCM.
- Encryption key is supplied via `CREDENTIALS_ENCRYPTION_KEY` environment variable.
- Credentials are write-only (never returned by any API).
- Bridge API tokens are hashed and salted using `BRIDGE_API_TOKEN_SALT`.

---

## Freeze Rule

The single-operator authentication model is part of the V3 public contract.
Multi-user RBAC requires a future ADR.
