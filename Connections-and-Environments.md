# Connections And Environments

Connections and environments are the foundation of DataPad++.

## Connections

A connection profile stores the information needed to reach a datastore.

Common fields include:

- connection name
- datastore type
- host and port
- database, schema, keyspace, or default database
- username and password
- local file path
- connection string
- read-only setting
- notes and tags

Not every datastore uses every field. SQLite, DuckDB, and LiteDB-style workflows care about files. Redis may only need host, port, and database number. MongoDB often uses a connection string or host/database/auth source. SQL Server may use a server, database, user, password, and trust-certificate setting.

## Creating A Connection

1. Open **Connections**.
2. Choose **Create Connection**.
3. Select the datastore type.
4. Choose the connection method tab.
5. Fill in the required fields.
6. Choose **Test Connection**.
7. Choose **Save**.

The connection is not added until you save it.

## Connection Methods

DataPad++ can show different connection-method tabs depending on the datastore.

Examples:

- **Host / Port**: server, port, database, username, password.
- **Connection String**: paste a native connection URI or provider string.
- **Local File**: choose or create a local database file.
- **Cloud / SDK**: use cloud identity or SDK-style settings where supported.

Use the method that matches how your team normally connects to that datastore.

## Testing A Connection

Use **Test Connection** before saving or editing a profile.

A good test should confirm:

- the host or file can be reached
- credentials work
- the selected database exists or can be opened
- the adapter can load basic metadata

If testing fails, review the error message. It may point to authentication, database name, network, TLS, local file permissions, or a missing server.

## Editing A Connection

Right-click a connection and choose **Edit Connection**.

Editing opens the connection profile drawer. Opening a query should not open this drawer.

## Read-Only Connections

Use read-only profiles when:

- connecting to production
- reviewing data without changing it
- sharing a profile with a teammate who should not write data
- testing a new adapter or query

Read-only profiles block live edits and write-like operations before they execute.

## Environments

Environments describe the context in which work happens.

Examples:

- Local
- Development
- QA
- Stage
- Production

An environment can have:

- a name
- a color
- risk level
- variables
- safe-mode settings
- confirmation settings

## Environment Inheritance In The Library

Library folders can be assigned an environment.

If a top folder uses Environment A, a child folder uses Environment B, and a file has no explicit environment, the file uses Environment B because it is the closest parent environment.

This helps keep saved queries and scripts aligned with the environment they are meant for.

## Practical Tips

- Use clear names like `Production PostgreSQL Reporting` or `Local Redis Fixture`.
- Mark important systems read-only first.
- Use colors to make production or high-risk environments stand out.
- Prefer connection strings when your organization already standardizes them.
- Keep passwords and tokens out of notes and query text.
