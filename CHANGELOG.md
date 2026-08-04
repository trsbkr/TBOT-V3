# Changelog

All notable changes to this repository are documented here. Versioning follows the scheme in `VERSION_MATRIX.md`.

## [Unreleased]

### Added
- ADR-001 through ADR-009 content committed.
- Root governance documentation (README, ARCHITECTURE, ADR_INDEX, SECURITY, ROADMAP, CONTRIBUTING, IMPLEMENTATION_STATUS).

### Fixed
- `.env.example` synchronized with canonical environment variable spec (`CREDENTIALS_ENCRYPTION_KEY`, `BRIDGE_API_TOKEN_SALT`).
- `VERSION_MATRIX.md` architecture version corrected to V3.1.1.

## chore(config): populate root configuration and governance files

- Populated `.gitignore`, `.env.example`, `pnpm-workspace.yaml`, `package.json`, `turbo.json`, `tsconfig.base.json`, `VERSION_MATRIX.md`.

## chore(repo): create complete V3 repository skeleton

- Established the full Stage 3 monorepo directory structure (apps/, packages/, docs/, configs/, scripts/, tests/, tools/, infrastructure/, .github/).
