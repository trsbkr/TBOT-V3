# Layout Hierarchy

Every route in the V3 Dashboard belongs to exactly one of the three persistent layouts defined below.

## 1. AppLayout (Authenticated Operational Shell)
- **Scope:** All standard operational routes (Trading, Performance, Configuration, Operations).
- **Components:** 
  - Persistent Left Sidebar (6-section navigation).
  - Persistent Topbar (Global status indicators, UTC clock, user profile).
  - Main Content Area (Renders the active child view).
- **Behavior:** Maintains state across route changes within the operational shell.

## 2. AdminLayout (Elevated Privilege Shell)
- **Scope:** Administration routes (`/admin/users`, `/admin/system`).
- **Components:**
  - Distinct visual styling (e.g., subtle border or background shift) to indicate elevated privilege context.
  - Restricted Sidebar (Admin-only navigation items).
  - Main Content Area.
- **Behavior:** Requires explicit ADMIN role verification on mount.

## 3. PublicLayout (Unauthenticated Shell)
- **Scope:** Help & Reference (`/help`).
- **Components:**
  - Minimal header (Logo, Login button).
  - No sidebar or topbar status indicators.
  - Main Content Area (Documentation rendering).
- **Behavior:** Accessible without authentication.