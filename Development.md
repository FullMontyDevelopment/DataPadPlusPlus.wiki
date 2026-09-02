# Development

This page is for contributors who want to build DataPad++ from source.

Most users should start with [Getting Started](Getting-Started) and download a release.

The maintained contributor instructions are [CONTRIBUTING.md](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/CONTRIBUTING.md) and [docs/contributing/development.md](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/docs/contributing/development.md).

## Repository Layout

```text
apps/desktop           Desktop app, React workbench, and Tauri host
apps/desktop/src       Frontend application code
apps/desktop/src-tauri Native host, commands, persistence, security, and adapters
packages/shared-types  Shared product contracts
docs                   Public and contributor documentation
tests/fixtures         Docker Compose fixtures and seed data
```

## Install

```bash
npm install
```

## Run

```bash
npm run tauri:dev
```

For frontend-only UI iteration:

```bash
npm run dev
```

## Build

```bash
npm run build
npm run tauri:build
```

## Quality Checks

```bash
npm run lint
npm run test
npm run check
npm run rust:fmt
npm run rust:check
npm run rust:test
npm run rust:clippy
npm run check:native
```

## Fixture Datastores

Use Docker fixtures when testing real datastore behavior locally.

```bash
npm run fixtures:up
npm run fixtures:seed
npm run fixtures:down
```

Optional profiles add broader coverage such as Redis Stack, search engines, graph stores, Cassandra, Oracle, analytics engines, and cloud-contract mocks.

## Contribution Guidelines

- Keep user-facing docs understandable.
- Make datastore experiences feel natural for that datastore.
- Keep dangerous actions explicit and previewable.
- Avoid storing secrets in normal workspace state.
- Add tests for user workflows and adapter safety.
- Prefer focused modules over huge files, but avoid splitting code just for ceremony.
