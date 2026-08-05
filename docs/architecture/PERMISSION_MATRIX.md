# Permission Matrix (RBAC)

 **⚠️ V3 Scope Clarification:** Version 3 implements a **single authenticated operator/admin account** with full administrative authority. The VIEWER, OPERATOR, and ANALYST roles documented below represent the **target future RBAC model** and are included for architectural planning only. They are **not implemented in V3** and shall not be treated as Phase 10 deliverables. Multi-user support is reserved for a future ADR.


Access to routes and actions is strictly controlled by Role-Based Access Control (RBAC). The frontend shall hide or disable UI elements for which the authenticated user lacks permission.

## Defined Roles
| Role | Scope |
|---|---|
| **VIEWER** | Read-only monitoring of system state, signals, and positions. |
| **OPERATOR** | Execute recommendations, manage live positions, and approve trades. |
| **ANALYST** | Access to analytics, trade journal, and shadow trading validation data. |
| **ADMIN** | Full system administration, configuration changes, and emergency overrides. |

## Route Access Matrix
| Route / Action | VIEWER | OPERATOR | ANALYST | ADMIN |
|---|---|---|---|---|
| Dashboard, Signals, Positions, Runtime | ✅ Read | ✅ Read | ✅ Read | ✅ Read |
| Trade Recommendations, Execution Queue | ❌ Denied | ✅ Read / Approve / Reject | ❌ Denied | ✅ Read / Approve / Reject |
| Trade Journal, Analytics, Shadow Trading | ❌ Denied | ❌ Denied | ✅ Read | ✅ Read |
| Strategy, Risk, Settings, Audit | ❌ Denied | ❌ Denied | ❌ Denied | ✅ Write |
| User Admin, System Admin | ❌ Denied | ❌ Denied | ❌ Denied | ✅ Write |
| Trigger Emergency Halt (Circuit Breaker) | ❌ Denied | ❌ Denied | ❌ Denied | ✅ Execute |