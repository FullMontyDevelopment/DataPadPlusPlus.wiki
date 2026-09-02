# Workspaces And Backups

Workspace schema **12** is the synchronized persisted contract. Schema version, cross-window workspace revision, and encrypted bundle format version are separate.

## Import And Export

- Export excludes secrets by default; including them is explicit and requires every selected vault reference to resolve.
- Import starts with the file, then passphrase, then an authenticated review of schema, size, counts, warnings, and secret availability.
- **Create New Workspace** is the default and accepts a name.
- **Replace Current Workspace** is destructive, retains current identity, and creates recovery state.
- Imported secrets require explicit opt-in and receive fresh DataPad++-owned vault references.
- Successful import updates the active workspace, Explorer workspace list, and tabs together.

## Backups And Size

Automatic backups are opt-in, encrypted, and rotate at 20 files. They preserve DataPad++ saved work and layout, not connected datastore contents.

**Analyze Workspace Size** and **Analyze Backup** report only counts and byte contributions. Persistence omits refreshable result/diagnostic payloads and bounds execution history while retaining drafts and saved work.

Complete guides: [Import Or Export A Workspace](https://datapad-plus-plus.org/docs/workspace-import-export) and [Analyze Workspace And Backup Size](https://datapad-plus-plus.org/docs/workspace-size-analysis)
