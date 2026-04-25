# Adapter Model

Universality uses a capability-driven adapter model. The desktop shell should not need to know every detail of every engine. Instead, each adapter declares what it supports and returns normalized results.

## Adapter Manifest

An adapter manifest includes:

- id
- engine
- family
- label
- maturity: `mvp`, `beta`, or `planned`
- capabilities
- default query language
- optional local database metadata

The UI uses the manifest to decide which controls, explorer surfaces, renderers, and actions should be available.

## Capabilities

Capabilities describe supported behavior such as:

- SQL editor
- document view
- key browser
- schema browser
- graph view
- time-series charting
- explain plan
- query profile
- metrics collection
- query cancellation
- local database creation
- import/export
- backup/restore
- permission inspection
- cloud IAM
- cost estimation

Adapters should only advertise capabilities that are backed by an operation, explorer surface, diagnostic response, renderer, or testable behavior.

## Result Normalization

Adapters return normalized payloads so the workbench can render different engines consistently. Payload types include table, JSON, document, key-value, raw, schema, graph, chart, diff, plan, metrics, series, search hits, profile, and cost estimate.

## Operation Model

Adapters expose a typed operation layer for workflows beyond free-form query execution. An operation manifest describes:

- operation id and label
- engine and family
- object scope
- risk level
- required capabilities
- supported renderers
- confirmation requirements
- whether the operation is preview-only

An operation plan describes the generated request, destructive status, estimated cost or scan impact, required permissions, confirmation text, and warnings.

## Permissions And Diagnostics

Permission inspection should explain effective roles, privileges, IAM signals, unavailable actions, and warnings. Diagnostics should surface plans, profiles, metrics, query history, cost estimates, and adapter warnings where an engine can provide them.

## Maturity Levels

- `mvp`: actively targeted for the first strong end-to-end workflows.
- `beta`: contract, preview, diagnostic, or partial live support is present while behavior is hardened.
- `planned`: acknowledged in roadmap but not yet promoted to a concrete adapter surface.

The public repository currently avoids presenting beta adapters as fully production-ready integrations.
