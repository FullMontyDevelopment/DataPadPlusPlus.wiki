# User Guide

DataPad++ is organized like a desktop workbench. You connect to datastores, explore objects, open query tabs, inspect results, and save useful work.

## The Main Workflow

1. **Create a connection** for the datastore you want to use.
2. **Choose an environment** if you need Local, QA, Stage, or Production context.
3. **Explore objects** in the connection tree or Explorer tab.
4. **Open a query** from a connection, table, collection, key group, index, or other object.
5. **Run the query or use the visual builder**.
6. **Review results** in the bottom panel.
7. **Save useful work** into the Library or to a local file.

## Main Areas Of The App

- **Activity bar**: the vertical bar on the left. It opens areas such as Connections, Library, Environments, and Settings.
- **Connections panel**: where saved datastore profiles are listed and grouped.
- **Editor tabs**: the main area where query tabs, explorer tabs, and other work tabs open.
- **Query toolbar**: contains Run, layout controls, builder/raw toggles, and datastore-specific query actions.
- **Results panel**: the bottom area for results, messages, query history, and details.
- **Library**: the place to save queries, scripts, snippets, notes, bookmarks, and snapshots.
- **Drawers and dialogs**: forms for editing connections, environments, save destinations, and operation previews.

See [UI Tour](UI-Tour) for a more detailed visual walkthrough.

## Connections

A connection profile tells DataPad++ how to reach a datastore.

Depending on the datastore, a connection may use:

- a local file path
- host and port
- database or keyspace name
- username and password
- a connection string
- cloud or SDK settings

Connections can be marked read-only. This is recommended for production or any system where accidental writes would be costly.

## Environments

Environments add context. They can represent Local, Dev, QA, Stage, Production, or any grouping that matters to you.

An environment can provide:

- a color
- a risk level
- variables
- confirmation rules
- safe-mode behavior

The environment is also used by the Library. A folder can define an environment, and child items inherit the nearest environment unless they override it.

## Query Tabs

Query tabs are opened explicitly. Selecting a connection should not automatically open a query.

Depending on the datastore, a query tab may show:

- a raw text editor
- a visual query builder
- a Redis key browser
- an Explorer view
- a split builder and raw editor

If a tab can be saved and has unsaved changes, the tab shows a change indicator. Tabs that cannot be saved, such as Explorer tabs, should not show that change indicator.

## Visual Builders

Builders help create valid queries without typing every detail manually.

Examples:

- MongoDB find builder
- SQL SELECT builder
- DynamoDB key-condition builder
- Cassandra partition-key builder
- Elasticsearch/OpenSearch query builder
- Redis/Valkey key browser

When both builder and raw query are visible, changing the builder updates the raw query immediately.

## Results

The Results panel adapts to the data shape.

- SQL and table-like results use a grid.
- MongoDB and JSON-like results use expandable document rows.
- Redis and Valkey keys use a type-aware key-value view.
- Search results can show hits, source payloads, and aggregations.
- Raw and JSON views are available when you need the original payload.

See [Results And Editing](Results-and-Editing) for details.

## Saving Work

Use the Library for work you want to keep inside the DataPad++ workspace. Use local files when you want a query or script saved somewhere on your machine.

The Library can hold:

- queries
- scripts
- snippets
- notes
- bookmarks
- snapshots

See [Library](Library) for the full workflow.

## Safety

DataPad++ tries to make risky actions clear before they happen.

You may see:

- disabled actions when the connection is read-only
- confirmation prompts for production-like environments
- operation previews before admin or destructive work
- warnings when an action might scan or modify a lot of data
- messages explaining why an action is not available

See [Safety Guide](Safety-Guide) before using DataPad++ against production systems.
