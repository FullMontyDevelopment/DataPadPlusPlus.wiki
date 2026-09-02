# Oracle Explorer And IntelliSense

Oracle metadata is server-paged and exactly ordered. Tables, Views, Materialized Views, and other large branches expose **Load more**:

- buffered children appear first;
- continuation pages merge without duplicates;
- quoted identifiers differing only by case stay distinct;
- failure preserves already loaded pages;
- Refresh restarts from the first page.

The query tab's schema selector is authoritative for completion. Object names load first, then larger column pages merge in the background. A partial catalog stays useful and retries through Ctrl/Cmd+Space or schema refresh. Pages from another connection, environment, tab, schema, or request generation are ignored.

Identifiers preserve exact case, quoting, Unicode, `$`, and `#` characters.

Complete guides: [Navigate Large Oracle Schemas](https://datapad-plus-plus.org/docs/oracle-explorer-intellisense) and [Oracle datastore reference](https://datapad-plus-plus.org/docs/datastores/oracle)
