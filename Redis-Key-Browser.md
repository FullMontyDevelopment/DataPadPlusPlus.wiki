# Redis Key Browser

Redis and Valkey use a native key-browser experience in DataPad++.

Instead of starting from an empty command editor, Redis tabs open into a browser where you can scan keys, filter by type, inspect values, and perform safe key edits where allowed.

## Opening The Redis Browser

1. Create or select a Redis or Valkey connection.
2. Open a new query from the connection.
3. The tab opens in **Key Browser** mode by default.

Use the query toolbar to switch between:

- **Key Browser**
- **Key Browser + Console**
- **Redis Console**

## Toolbar

The Redis toolbar includes:

- tree/list view toggle
- key type dropdown
- key pattern filter
- refresh
- add key
- scan status
- Scan more
- columns control

## Filtering Keys

Use the pattern input to filter key names.

Examples:

- `*` for all keys
- `account:*`
- `product:*`
- `session:*`

Use the type dropdown to filter by Redis data type where supported.

## Tree And List Views

Tree view groups keys by separators such as `:`.

List view shows keys as a flatter list.

Use whichever view makes the current keyspace easier to scan.

## Scan More

Redis key browsing uses scan behavior instead of loading every key at once.

If more keys are available, choose **Scan more** to continue. This keeps large Redis databases responsive.

## Selecting A Key

Click a key to load it into the Results panel.

DataPad++ can show:

- key name
- type
- TTL
- memory usage
- object encoding
- length or cardinality
- value sample

## Supported Core Types

DataPad++ can inspect common Redis types:

- string
- hash
- list
- set
- sorted set
- stream

Type-aware editing is available for supported writable connections and safe environments.

## Redis Stack And Modules

When Redis Stack or modules are available, DataPad++ can detect additional types and commands where the server supports them.

Examples:

- JSON
- TimeSeries
- Bloom and Cuckoo filters
- Count-Min Sketch
- TopK
- t-digest
- vector-style values where available

If a command or module is missing, DataPad++ should show the action as unavailable with a reason instead of failing unexpectedly.

## Adding And Deleting Keys

Use **Add Key** to create a new key where the connection is writable.

Deleting a key is only allowed for a concrete selected key. Wildcard deletes are never run from the browser.

Read-only connections, high-risk environments, and safe-mode settings can block or require confirmation before edits.

## Raw Console

Use **Redis Console** mode when you need to type commands directly.

The browser state is preserved when switching between the key browser and console layouts.
