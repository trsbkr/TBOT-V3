# Error Contract Freeze — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV  
**Source:** Part 2 §5.5, Part 2 §5.8, Stage 4 Site Map V3

All public API errors shall conform to a single response schema.

---

## Standard Error Schema

{
  "error": {
    "code": "STRING",
    "message": "STRING",
    "correlation_id": "UUID",
    "timestamp": "ISO-8601"
  }
}

---

## Frozen Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| UNAUTHORIZED | 401 | Authentication required or failed. |
| FORBIDDEN | 403 | Authenticated but not authorized for this action. |
| VALIDATION_ERROR | 400 | Request payload failed schema validation. |
| NOT_FOUND | 404 | Requested resource does not exist. |
| RECOMMENDATION_EXPIRED | 409 | Recommendation can no longer be approved. |
| CIRCUIT_BREAKER_HALTED | 423 | System is in HALTED state; action blocked. |
| RISK_LIMIT_EXCEEDED | 422 | Trade rejected by Risk Engine. |
| RUNTIME_UNAVAILABLE | 503 | Strategy or Bridge runtime is unavailable. |
| BRIDGE_TIMEOUT | 504 | Bridge did not acknowledge within timeout. |
| BROKER_REJECTED | 422 | Broker rejected the order. |
| INTERNAL_ERROR | 500 | Unexpected server error. |
| CONFLICT | 409 | Resource state conflict (e.g. already halted). |
| RATE_LIMITED | 429 | Too many requests. |

---

## Rules

1. Every error response must include code, message, correlation_id, and timestamp.
2. No free-form error messages without a frozen code.
3. correlation_id must be propagated across REST, events, and bridge messages for traceability.
4. Security-sensitive details (credentials, tokens, stack traces) must never appear in the message field.

---

## Freeze Rule

These error codes are now part of the V3 public contract.
Any addition or rename requires a new approved ADR.
