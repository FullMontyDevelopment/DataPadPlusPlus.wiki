# Architecture

Universality is organized as a modular desktop workstation with clear boundaries between UI, application coordination, shared domain contracts, adapters, and native infrastructure.

## UI Layer

The React workbench owns layout and interaction:

- activity bar, sidebar, editor tabs, toolbar, bottom panel, right drawer, and status bar
- connection and environment editing
- query editing
- explorer and structure views
- result renderers
- command palette, saved work, lock overlay, and diagnostics surfaces

The UI should respond to adapter capabilities rather than special-casing every engine.

## Application Layer

The application layer coordinates:

- active connection, environment, and tab selection
- workspace state transitions
- environment resolution and variable preview
- guardrail evaluation
- saved work updates
- execution requests
- diagnostics refresh
- import/export flows

In browser preview mode, the runtime client simulates enough behavior for UI iteration. In Tauri mode, it calls native commands.

## Domain Contracts

Shared TypeScript contracts under `packages/shared-types` define:

- datastore families and engines
- connection, auth, and environment profiles
- adapter capabilities and manifests
- runtime request and response contracts
- query tab state and result payloads
- saved work, diagnostics, guardrails, and workspace snapshots

These contracts keep the UI and native host aligned.

## Adapter Layer

Rust adapters isolate datastore-specific behavior behind a common contract:

- connection validation
- metadata exploration
- query or command execution
- result normalization
- operation manifests and operation plans
- permission inspection
- diagnostics
- cancellation and pagination where supported

The adapter registry lets the app discover engine support and maturity from manifests.

## Infrastructure Layer

The Tauri native host provides privileged desktop services:

- command registration and IPC
- persistence
- secret storage integration
- local file selection and local database creation
- encrypted workspace import/export
- diagnostics
- OS integration and release packaging

## Data Flow

1. The user selects a connection and environment.
2. The application layer resolves variables and evaluates guardrails.
3. The runtime client sends a normalized request to Tauri or browser-preview logic.
4. The adapter validates the request, performs metadata or execution work, and normalizes the response.
5. The UI selects result renderers from payload metadata and adapter capabilities.
6. The user can inspect, page, export, save, or reopen the work.
