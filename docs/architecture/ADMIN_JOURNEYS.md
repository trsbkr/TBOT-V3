# Administrator Journeys

These flows define the elevated interactions reserved for the ADMIN role.

## 1. Configure Strategy Filters
System Settings / Strategy → Select Strategy Configuration → Toggle ADR-004 configurable filters (e.g., enable Volume Confirmation) → Adjust lot sizing modes (ADR-002) → Save & Validate configuration.

## 2. Trigger Emergency Halt
Dashboard (Red Status Indicator) → System Administration → Locate Emergency Controls → Click "Trigger Emergency Halt" → Type "HALT" in confirmation modal → System transitions to HALTED state → Pending orders cancelled, open positions managed per policy.

## 3. Manage User Access
User Administration → View active user list → Select user → Modify role assignment (VIEWER, OPERATOR, ANALYST, ADMIN) → Save changes → Audit event logged.

## 4. Review Audit Trail
Audit & Events → Filter by event type (e.g., Credential Update, Emergency Stop) → Review immutable operational log entries → Export report if required.