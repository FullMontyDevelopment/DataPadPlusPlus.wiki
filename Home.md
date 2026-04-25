# Universality Wiki

Universality is a desktop-first datastore workbench for exploring, querying, inspecting, and managing many datastore families from one local application.

The project is in early development. The current repository includes the Tauri desktop foundation, React workbench, Rust native command surface, shared datastore contracts, adapter catalog, fixtures, and public architecture documents. The long-term direction is a capability-driven workstation that supports SQL, document, key-value, graph, time-series, wide-column, search, warehouse, and embedded OLAP systems without forcing every engine into a SQL-shaped model.

## Current Status

Universality is usable as a development workbench foundation, not a polished production release. Public docs intentionally separate current capabilities from roadmap intent:

- Current app foundation: desktop shell, local workspace state, connection and environment profiles, query tabs, explorer and structure surfaces, guardrails, saved work, diagnostics, import/export, fixtures, and e2e plumbing.
- MVP adapter focus: PostgreSQL, CockroachDB, SQL Server / Azure SQL, MySQL, MariaDB, SQLite, MongoDB, and Redis.
- Beta and roadmap adapters: broader datastore support represented through contracts, manifests, operation planning, permissions, diagnostics, and preview behavior.

## Pages

- [Getting Started](Getting-Started)
- [User Guide](User-Guide)
- [Architecture](Architecture)
- [Adapter Model](Adapter-Model)
- [Datastore Roadmap](Datastore-Roadmap)
- [Security And Safety](Security-and-Safety)
- [Development](Development)
- [Testing](Testing)

## Repository

- Main repo: [GarethMonty/Universality](https://github.com/GarethMonty/Universality)
- README: [README.md](https://github.com/GarethMonty/Universality#readme)
- Architecture docs: [docs/architecture](https://github.com/GarethMonty/Universality/tree/main/docs/architecture)
