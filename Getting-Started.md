# Getting Started

This page covers local setup for contributors and early testers.

## Prerequisites

- Node.js 24+
- npm 11+
- Rust stable toolchain
- Tauri platform prerequisites from the official Tauri docs
- Docker, if you plan to run datastore fixtures
- On Windows, Visual Studio C++ desktop workload and the Windows SDK for native Tauri builds

## Install

From the repository root:

```bash
npm install
```

## Run The Desktop App

```bash
npm run tauri:dev
```

This starts the Vite frontend and launches the Tauri desktop shell.

## Run The Frontend Preview

```bash
npm run dev
```

The preview runs at `http://127.0.0.1:1420`. It is useful for UI iteration and browser-based preview state, but it does not provide every native desktop capability.

## Build

```bash
npm run build
npm run tauri:build
```

## Validate The Workspace

```bash
npm run check
npm run check:native
npm run check:all
```

`npm run check` covers lint, tests, and frontend build. `npm run check:native` covers Rust formatting, check, tests, and clippy. `npm run check:all` runs both sets.

## Fixtures

Fixture commands use Docker Compose and seed scripts under `tests/fixtures`.

```bash
npm run fixtures:up
npm run fixtures:seed
npm run fixtures:down
```

Expanded fixture commands:

```bash
npm run fixtures:up:profile
npm run fixtures:up:all
npm run fixtures:seed:all
```

## Common Setup Notes

- If native builds fail on Windows, confirm the Visual Studio C++ desktop workload and Windows SDK are installed.
- If Linux Tauri builds fail, install the WebKitGTK and desktop integration packages required by Tauri.
- If fixture tests cannot connect, confirm Docker is running and ports from `tests/fixtures/docker-compose.yml` are not already in use.
- If frontend preview behavior differs from the desktop app, check whether the command depends on Tauri IPC or native desktop services.
