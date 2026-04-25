# Development

Universality is a workspace with a Tauri desktop app and shared TypeScript contracts.

## Layout

```text
apps/desktop           React workbench, Vite app, and Tauri host
apps/desktop/src       Frontend application code
apps/desktop/src-tauri Rust native host, commands, persistence, security, adapters
packages/shared-types  Shared contracts and datastore catalog
docs                   Architecture, contribution, and testing docs
tests/fixtures         Docker Compose fixtures and seed data
```

## Core Commands

```bash
npm install
npm run dev
npm run tauri:dev
npm run build
npm run tauri:build
```

## Quality Commands

```bash
npm run lint
npm run test
npm run check
npm run rust:fmt
npm run rust:check
npm run rust:test
npm run rust:clippy
npm run check:native
npm run check:all
```

## Coding Expectations

- Keep shared contracts engine-neutral when possible.
- Isolate datastore-specific logic inside adapters or family modules.
- Prefer capability checks over engine-name checks in UI code.
- Keep privileged desktop behavior behind Tauri commands.
- Redact sensitive data in tests, fixtures, logs, diagnostics, screenshots, and docs.
- Add tests for adapter contracts, guardrails, migrations, and result normalization.

## Adding An Adapter

1. Extend shared contracts only if the existing family, capability, request, or result shapes cannot represent the engine.
2. Add or update the adapter manifest and datastore catalog entry.
3. Implement validation, metadata discovery, execution or request planning, result normalization, permissions, diagnostics, and pagination where appropriate.
4. Keep writes, destructive operations, and costly cloud operations guarded or preview-only until explicitly hardened.
5. Add contract tests and fixture-backed tests where live local fixtures are practical.
6. Add UI affordances only for capabilities the adapter declares.

## Fixtures

Use Docker fixture commands from the repository root:

```bash
npm run fixtures:up
npm run fixtures:seed
npm run fixtures:down
```

Use `fixtures:up:all` and `fixtures:seed:all` for broader fixture coverage.

## CI

The CI workflow runs frontend checks, TypeScript build, Rust formatting/check/test/clippy, adapter integration tests, desktop e2e on Linux, and native smoke builds. Keep local commands aligned with `.github/workflows/ci.yml`.
