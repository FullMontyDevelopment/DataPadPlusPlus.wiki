# Datastore Roadmap

DataPad++ is growing toward a broad multi-datastore desktop workbench.

Current evidence and engineering history live in the repository's [datastore readiness reference](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/docs/architecture/datastore-readiness.md) and [completion tracker](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/docs/architecture/native-completion-tracker.md). User-facing action availability is documented at [datapad-plus-plus.org/docs/datastores](https://datapad-plus-plus.org/docs/datastores).

The guiding idea is that each datastore should feel like itself. SQL should feel like SQL. MongoDB should feel document-first. Redis should feel key-first. Search engines should feel search-first.

## Main Completion Focus

The current main focus is:

- PostgreSQL
- CockroachDB
- SQL Server and Azure SQL
- MySQL
- MariaDB
- SQLite
- MongoDB
- Redis and Valkey
- Elasticsearch and OpenSearch
- DynamoDB
- Cassandra

These engines should receive the strongest everyday workflows: connection, exploration, querying, results, safe edits, diagnostics, and datastore-specific UI.

## Broader Roadmap

The broader roadmap includes:

- Oracle
- TimescaleDB
- Cosmos DB
- LiteDB
- Memcached
- Neo4j
- Amazon Neptune
- ArangoDB
- JanusGraph
- InfluxDB
- Prometheus
- OpenTSDB
- ClickHouse
- DuckDB
- Snowflake
- BigQuery

Some of these may appear as beta, preview, local fixture, mock, or read-oriented experiences before they are production-ready.

## Experience Goals

Each mature datastore should eventually have:

- accurate object tree
- relevant right-click actions
- connection testing
- query execution
- visual builder where useful
- result renderers that fit the data
- safe data editing where possible
- permissions and disabled reasons
- diagnostics and performance hints
- guarded operation previews for risky actions

## Conservative Defaults

DataPad++ should stay conservative by default:

- read-only blocks writes
- production-like environments require more care
- destructive actions use previews
- wildcard deletes are not executed from browsers
- costly operations show warnings
- secrets are redacted by default
