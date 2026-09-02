# Adapter Model

This page is for contributors. Users do not need to understand the adapter model to use DataPad++.

The maintained adapter contract is [docs/architecture/adapter-model.md](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/docs/architecture/adapter-model.md).

DataPad++ uses datastore adapters so each engine can behave in the way users expect.

## What An Adapter Provides

An adapter can provide:

- connection testing
- object browsing
- query execution
- visual builder support
- result rendering hints
- safe editing support
- diagnostics
- permissions
- operation previews

## Why This Matters

Different datastores have different natural workflows.

Examples:

- SQL users expect schemas, tables, views, SQL editors, and execution plans.
- MongoDB users expect databases, collections, documents, indexes, and aggregation-style workflows.
- Redis users expect key scanning, key types, TTLs, and type-aware value editing.
- Search users expect indexes, mappings, query DSL, hits, highlights, and aggregations.
- Cassandra users expect keyspaces, tables, and partition-key-first querying.

Adapters let the UI expose those differences without turning the whole app into datastore-specific code.

## Maturity

Datastore support may be:

- strong enough for regular workflows
- beta or preview
- read-oriented
- fixture-backed
- roadmap-only

Public docs should be honest about the state of each datastore experience.

## Safety

Adapters should only enable writes when they can identify the target safely.

Destructive and administrative operations should be previewed before execution.
