# Architecture

This page is for contributors who want a high-level view of how DataPad++ is assembled. Users should start with the [User Guide](User-Guide).

The maintained architecture reference is [docs/architecture/overview.md](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/docs/architecture/overview.md).

DataPad++ is a desktop datastore workbench with a React UI, a Tauri native host, shared TypeScript contracts, and Rust datastore adapters.

## Main Layers

### Workbench UI

The UI owns the visible desktop experience:

- activity bar
- Connections panel
- Library
- Environments
- editor tabs
- query toolbar
- results panel
- drawers and dialogs
- visual query builders
- datastore-specific result views

### Application State

Application state coordinates:

- active connection and environment
- open tabs
- query execution
- result history
- Library items
- drawer and panel layout
- safe-edit and operation-preview workflows

### Shared Contracts

Shared contracts define common shapes for connections, environments, query tabs, builders, result payloads, diagnostics, operations, and datastore capabilities.

These contracts keep the UI and native host aligned.

### Native Host

The Tauri host provides desktop capabilities:

- secure persistence
- secret storage integration
- local file access
- native commands
- datastore adapter dispatch
- import/export
- release packaging support

### Datastore Adapters

Adapters isolate datastore-specific behavior:

- connection testing
- metadata discovery
- query execution
- result normalization
- safe data edits
- diagnostics
- permission inspection
- guarded operation planning

The app should expose features based on what an adapter supports rather than hardcoding every datastore in unrelated UI code.

## Contributor Principle

Datastore features should feel native to the datastore while still fitting into the same DataPad++ workbench.
