# User Guide

Universality presents datastore work as a desktop workbench: connections, environments, explorer views, query tabs, results, saved work, and diagnostics live together.

## Connections

Connection profiles describe where and how Universality should reach a datastore. Profiles include engine, family, host, port, database, connection mode, tags, read-only mode, notes, and authentication metadata.

Secrets should be stored through the desktop secret path where available. Regular workspace state should keep secret references rather than raw secret values.

## Environments

Environments let a connection behave differently in local, QA, staging, and production contexts. They can hold variables, inherit from another environment, mark sensitive keys, and apply risk settings.

Important environment fields:

- risk: `low`, `medium`, `high`, or `critical`
- safe mode: applies stricter behavior to risky workflows
- confirmation requirement: asks for explicit confirmation before sensitive actions
- sensitive keys: redact selected values in previews and exports

## Query Tabs

Query tabs are tied to a connection and environment. Universality chooses editor labels and query language from the active datastore family. Tabs can be renamed, saved, reopened from saved work, and recovered after close.

Execution can run the whole tab, selected text, or an explain-style mode where the adapter supports it.

## Explorer And Structure Views

The explorer presents metadata in a family-aware way. SQL engines expose schemas, tables, views, functions, indexes, and similar objects. Document stores expose databases, collections, indexes, and sample-oriented structures. Key-value stores expose key browser and diagnostic surfaces where available.

The structure view gives a higher-level map of objects, relationships, groups, metrics, and inferred links. It is driven by normalized adapter responses rather than UI-specific datastore branches.

## Results

Adapters normalize responses into renderer-friendly payloads. Supported renderer types include:

- table
- JSON and document
- key-value
- raw text
- schema
- graph
- chart and series
- diff
- plan, profile, metrics, and cost estimate
- search hits

Large results should be paged or streamed where supported. Result surfaces preserve notices, duration, truncation, row-limit, and continuation metadata.

## Saved Work

Saved work stores reusable queries, templates, snippets, snapshots, investigation packs, bookmarks, and notes. A saved query can reopen into a tab, and edited saved queries prompt before closing so changes are not lost accidentally.

## Guardrails

Guardrails protect high-trust workflows:

- read-only profiles block writes before execution
- higher-risk environments can require confirmation
- destructive-looking statements can be blocked or warned
- unresolved variables prevent unsafe connection or execution paths
- preview-only adapter operations identify themselves before mutation

## Lock, Import, Export, And Diagnostics

The workspace can be locked from the desktop shell. Import/export uses encrypted Universality bundle payloads. Diagnostics summarize runtime, platform, app version, counts, warnings, and adapter health signals without intentionally exposing secrets.
