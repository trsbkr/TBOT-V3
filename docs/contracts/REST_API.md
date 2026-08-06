# REST API Contract Freeze — Stage 5

**Status:** Frozen  
**Authority:** MAIN DEV  
**Source:** Stage 4 Site Map V3 + Frozen Architecture

No endpoint may introduce a concept that does not already exist in ADR-001–009 or the Site Map V3.

---

## 1. Runtime & Dashboard

| Method | Path | Description |
|--------|------|-------------|
| GET | /runtime/status | Current runtime status |
| GET | /runtime/heartbeat | Latest heartbeat data |
| GET | /dashboard/summary | Dashboard summary payload |
| GET | /events/recent | Recent operational events |

---

## 2. Signals & Recommendations

| Method | Path | Description |
|--------|------|-------------|
| GET | /signals | Multi-timeframe signals |
| GET | /recommendations | List of active recommendations |
| GET | /recommendations/{id} | Single recommendation detail |
| POST | /recommendations/{id}/approve | Approve a recommendation |
| POST | /recommendations/{id}/reject | Reject a recommendation |

---

## 3. Execution & Positions

| Method | Path | Description |
|--------|------|-------------|
| GET | /execution/queue | Current execution queue |
| GET | /positions | Open live positions |
| GET | /positions/{id} | Single position detail |

---

## 4. Journal & Analytics

| Method | Path | Description |
|--------|------|-------------|
| GET | /journal | Trade journal entries |
| GET | /journal/{id} | Single journal entry |
| GET | /analytics/summary | High-level performance summary |
| GET | /analytics/performance | Detailed performance metrics |

---

## 5. Strategy & Risk

| Method | Path | Description |
|--------|------|-------------|
| GET | /strategy | Current strategy configuration |
| PUT | /strategy | Update strategy configuration |
| GET | /risk | Current risk configuration |
| PUT | /risk | Update risk configuration |

---

## 6. Operations

| Method | Path | Description |
|--------|------|-------------|
| GET | /runtime/components | Health of runtime components |
| GET | /audit/events | Audit trail |
| GET | /settings | System settings |
| PUT | /settings | Update system settings |

---

## 7. Administration (Single Operator)

| Method | Path | Description |
|--------|------|-------------|
| POST | /system/halt | Trigger emergency halt |
| POST | /system/resume | Clear halt / resume operations |

---

## Explicitly Excluded from V3

- /admin/users (Future multi-user scope)
- /webhooks/tradingview (Future extension)
- Any endpoint that implies multi-user RBAC

---

## Freeze Rule

These endpoints constitute the V3 public REST surface.
Any addition or removal requires a new approved ADR.

### RECOMMENDATION Mode Persistence Rule

When `ExecutionMode = RECOMMENDATION`, every generated recommendation is automatically persisted as a **shadow trade record** for analytics, journaling, model evaluation, and audit purposes.

These shadow records are tagged with:
- `trade_type = SHADOW`
- `execution_mode = RECOMMENDATION`

They do **not** participate in:
- Category A loss accounting
- Recovery Authorization
- Daily Safety Ceiling enforcement
- Circuit Breaker trigger calculations

because the bot does not own the live execution lifecycle in RECOMMENDATION mode.
