# Datastore Roadmap

Universality's north star is a capability-driven desktop workbench for many datastore families. The product should support each engine on its own terms rather than treating every datastore as SQL with different branding.

## Families

The shared contract supports these families:

- SQL
- document
- key-value
- graph
- time-series
- wide-column
- search
- warehouse
- embedded OLAP

## MVP Focus

The first strong workflows focus on:

- PostgreSQL
- CockroachDB
- SQL Server / Azure SQL
- MySQL
- MariaDB
- SQLite
- MongoDB
- Redis

These engines represent the initial SQL, document, local file, and cache workbench paths.

## Beta Adapter Surface

The broader catalog includes beta adapter surfaces for:

- Oracle
- TimescaleDB
- DynamoDB
- Cassandra
- Cosmos DB
- LiteDB
- Valkey
- Memcached
- Neo4j
- Amazon Neptune
- ArangoDB
- JanusGraph
- InfluxDB
- Prometheus
- OpenTSDB
- Elasticsearch
- OpenSearch
- ClickHouse
- DuckDB
- Snowflake
- BigQuery

Beta means the adapter may expose manifests, operation planning, permissions, diagnostics, request builders, preview behavior, or partial live behavior. It should not be read as a guarantee of complete production support.

## Implementation Waves

Wave 1: foundation and local SQL.

- Split adapter infrastructure into registry, shared contracts, runtime helpers, and family modules.
- Deepen PostgreSQL-compatible paths, SQL Server, MySQL/MariaDB, SQLite, DuckDB, ClickHouse, and TimescaleDB.

Wave 2: document, cache, search, and time-series.

- Deepen MongoDB, Redis/Valkey, Memcached, Elasticsearch/OpenSearch, InfluxDB, Prometheus, and OpenTSDB.

Wave 3: graph and wide-column.

- Build out Cassandra, Neo4j, ArangoDB, JanusGraph, and graph-oriented renderers and guardrails.

Wave 4: cloud and managed adapters.

- Add typed request builders, dry-run or cost previews, IAM inspection, and credential-gated live tests for DynamoDB, Cosmos DB, Neptune, Snowflake, and BigQuery.

## Guardrail Direction

Universality should remain conservative by default:

- read-only profiles block writes
- production and safe-mode environments require confirmation for risky work
- destructive, costly, profiling, backup, restore, import, export, and cloud-cost operations surface warnings
- permission-aware disabled actions explain why an action is unavailable
- large results use paging or streaming instead of unbounded fetching
- secret values are redacted by default

The detailed roadmap lives in the main repository at `docs/architecture/datastore-adapter-roadmap.md`.
