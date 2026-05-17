# Results And Editing

The Results panel shows data returned by queries, key inspections, explorer inspections, and diagnostics.

## Results Panel Tabs

The bottom panel can show:

- **Results**: the main returned data.
- **Messages**: errors, warnings, notices, and diagnostics.
- **Query History**: recent executions for the active tab.
- **Details**: metadata, plans, profiles, or other supporting information.

## Table Results

Table results are used for SQL and other row-shaped data.

Useful behavior:

- full-width grid
- sticky column headers
- row numbers
- row selection from the row-number column
- cell and row selection
- keyboard copy shortcuts
- column resizing
- large-result virtualization

Use table results for row-oriented data such as SQL query output, tabular metadata, or flattened search results.

## Document Results

Document results are used for MongoDB, JSON-like payloads, and nested data.

Useful behavior:

- each root document is labeled by its id value
- child fields are expandable
- field, type, and value are shown in columns
- type badges use color
- child rows are collapsed by default
- fields can be dragged into query builders

Double-click a field, value, or type to edit where the datastore supports safe editing. Type dropdowns are hidden until editing starts.

## Dragging Fields Into Builders

Document fields can be dragged into query builders.

Examples:

- Drop a field into **Filters** to create a filter using that field and value.
- Drop a field into **Projection** to include or exclude it.
- Drop a field into **Sort** to order by it.

This is useful when you are building a query from example data.

## Key-Value Results

Key-value results are used for Redis, Valkey, and similar stores.

For Redis and Valkey, DataPad++ can show:

- key name
- type
- TTL
- memory usage
- encoding
- length or cardinality
- bounded value samples

Type-aware editors can support strings, hashes, lists, sets, sorted sets, streams, and supported module values where the server exposes them.

## JSON And Raw Views

Use JSON when you need the structured payload.

Use Raw when you need the closest text representation of the returned result.

Raw should show returned data, not the query text that was submitted.

## Safe Inline Editing

DataPad++ only enables live editing when the target is clear.

Examples:

- SQL row edits need table and primary-key context.
- MongoDB document edits need collection and document id context.
- Redis edits need a concrete key.
- DynamoDB edits need complete item keys.
- Cassandra edits need complete primary-key conditions.

If DataPad++ cannot identify the target safely, the action is disabled or shown as a preview plan.

## Messages And Errors

When something fails, open **Messages**.

Messages may include:

- database errors
- runtime notices
- SQL dialect hints
- permission problems
- read-only or safe-mode blocks
- unsupported adapter actions

## Runtime And Counts

The result footer keeps status compact. It can show a concise row or document count and query runtime.

Large document results may page. Non-document table results are normally shown using virtualization rather than local result paging.
