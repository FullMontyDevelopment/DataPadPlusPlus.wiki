# Exploring And Querying

DataPad++ is designed around exploring first, then querying with the right tool for the datastore.

## Explore Objects

Open Explorer from a connection or object menu.

Explorer helps answer questions such as:

- What databases or schemas exist?
- Which tables or collections are available?
- What columns or fields can I query?
- Which indexes exist?
- Are there views, functions, procedures, or materialized views?
- What key groups exist in Redis?
- What mappings exist in a search index?

The object tree changes by datastore type.

## SQL Objects

SQL databases can show:

- databases
- schemas
- tables
- views
- columns
- indexes
- constraints
- functions
- stored procedures where supported

Right-clicking a table can open a scoped query, inspect schema, plan table operations, refresh that part of the tree, or show other actions supported by that engine.

## MongoDB Objects

MongoDB can show:

- databases
- collections
- indexes
- sampled document fields

Opening a collection can create a query tab with the Mongo find builder.

## Redis And Valkey Objects

Redis and Valkey focus on keys.

Use the Redis key browser to:

- filter by key pattern
- filter by key type
- scan more keys
- switch between tree and list views
- inspect a selected key in Results
- add or delete keys where allowed

## Search Objects

Elasticsearch and OpenSearch can show:

- indexes
- aliases
- data streams
- mappings
- search-oriented metadata

Query tabs can use a search DSL builder or raw query JSON.

## Query Tabs

Open a query explicitly from:

- a connection context menu
- an object context menu
- a child item in the connection tree
- a Library item
- the tab strip

Selecting a connection should not create a query automatically.

## Raw Query Mode

Use raw mode when you want full control.

Examples:

- SQL text
- MongoDB query JSON
- Redis commands
- Elasticsearch/OpenSearch Query DSL
- CQL
- PartiQL or provider-specific query text

## Visual Builders

Builders are available where the query shape is common enough to make visual editing useful.

Current builder styles include:

- MongoDB find builder
- SQL SELECT builder
- DynamoDB key-condition builder
- Cassandra partition-key builder
- search query builder
- Redis key browser

The toolbar lets you choose the layout:

- Builder and Raw
- Builder only
- Raw only

## Running Queries

Use the **Run** button or the keyboard shortcut configured for running a query.

Review the Messages tab if a query fails. DataPad++ tries to provide datastore-specific hints, such as SQL dialect issues or missing object names.

## Scoped Queries

Scoped queries start with context.

Examples:

- a SQL table query knows the table
- a MongoDB collection query knows the collection
- a Redis key browser knows the connection and database
- a search query knows the index

Scoped queries reduce setup work and help avoid querying the wrong object.

## Query History

The Results panel includes Query History. Use it to see what ran recently, how long it took, and whether it produced messages or errors.
