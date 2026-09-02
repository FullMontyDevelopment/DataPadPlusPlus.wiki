# Testing

Testing matters because DataPad++ works with credentials, live data, and potentially risky operations.

The maintained test contract is [docs/testing/strategy.md](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/docs/testing/strategy.md).

## User-Facing Areas To Test

Important user workflows include:

- creating and testing connections
- switching connection methods
- opening Explorer
- opening scoped query tabs
- using visual builders
- running raw queries
- inspecting results
- dragging document fields into builders
- saving to the Library
- moving Library folders and files
- editing values safely
- confirming or blocking risky operations
- downloading and launching release artifacts

## Local Checks

Run:

```bash
npm run test
npm run lint
npm run build
npm run check
```

## Native Checks

Run:

```bash
npm run rust:fmt
npm run rust:check
npm run rust:test
npm run rust:clippy
npm run check:native
```

## Fixture Tests

Fixture-backed tests use Docker.

```bash
npm run fixtures:up
npm run fixtures:seed
npm run rust:test
npm run fixtures:down
```

Use optional fixture profiles for broader datastore coverage.

## Release Checks

Before publishing a release:

- verify the release workflow completed
- confirm installer assets exist, not only source-code archives
- download at least one platform artifact
- install or launch it
- create or open a connection
- run a simple query
- confirm the app version matches the release

## Safety Tests

Safety behavior should cover:

- read-only connections blocking writes
- production environments requiring confirmation
- disabled actions explaining why they are disabled
- destructive operations previewing before execution
- secrets not appearing in logs or plain exports
