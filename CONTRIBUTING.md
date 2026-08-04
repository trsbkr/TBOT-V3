# Contributing

## Workflow

All work is done via VS Code + Git Bash. Direct commits to `main` are not permitted.

1. `git checkout -b <type>/<short-description>` (e.g., `feat/risk-engine`, `fix/heartbeat-timeout`, `sync/stage3-finalize`)
2. Make changes on the branch.
3. `git add .`
4. `git commit -m "type(scope): description"` (see commit convention below)
5. `git push -u origin <branch-name>`
6. Open a Pull Request into `main`.

Reviews required per the responsibility matrix in the V3 Master Architecture (Part 9): Q.P DEV for documentation/contract fidelity, C.A DEV for runtime/security consistency, MAIN DEV for final approval.

Merge via **Squash and Merge** to keep `main` history clean.

## Commit Convention

```text
type(scope): short description

- optional bullet detail
- optional bullet detail
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `sync`.

## Architectural Compliance

No pull request may:

- duplicate business logic that already has a canonical owner (see `ARCHITECTURE.md`)
- introduce an undocumented API endpoint
- modify the database schema without an accompanying migration
- contradict an approved ADR without a new ADR superseding it

See the V3 Master Architecture, Part 8, Chapter 21 for full pull request and code review requirements. 