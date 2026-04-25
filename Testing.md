# Testing

Testing is a product feature for Universality because datastore access, secret handling, and production safeguards are high-trust workflows.

## Unit Tests

Unit tests should cover:

- environment variable resolution
- workspace snapshot migration
- capability-driven UI selection
- query tab and saved work helpers
- guardrail decisions
- result renderer selection
- theme and layout state behavior

Run:

```bash
npm run test
```

## Frontend Quality

Run:

```bash
npm run lint
npm run build
npm run check
```

`npm run check` runs lint, tests, and frontend build.

## Rust Checks

Run:

```bash
npm run rust:fmt
npm run rust:check
npm run rust:test
npm run rust:clippy
npm run check:native
```

Adapter contract tests should verify manifests, operation ids, required capabilities, permission surfaces, diagnostics, preview-only behavior, safe validation before network access, and normalized result payloads.

## Fixture Tests

Fixture-backed tests use Docker services for local datastore coverage. Typical flow:

```bash
npm run fixtures:up
npm run fixtures:seed
npm run rust:test
npm run fixtures:down
```

Some integration tests use environment variables such as `UNIVERSALITY_FIXTURE_RUN` and datastore-specific host, port, database, user, and password values.

## Desktop E2E

Desktop e2e tests use Tauri driver and WebDriverIO.

```bash
npm run e2e:desktop
npm run check:e2e
```

E2E scenarios should cover connection creation, explorer loading, structure views, query execution, result rendering, saved work, diagnostics, import/export, and guardrail confirmation paths.

## CI Gates

Pull requests should keep these gates healthy:

- lint
- unit tests
- frontend build
- Rust formatting
- Rust check
- Rust tests
- Rust clippy
- adapter integration fixtures
- desktop e2e where platform support is available
