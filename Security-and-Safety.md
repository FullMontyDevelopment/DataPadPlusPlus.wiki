# Security And Safety

This page is a contributor-oriented companion to the [Safety Guide](Safety-Guide). Users should start with the Safety Guide first.

The maintained repository contract is [docs/architecture/security-and-safety.md](https://github.com/FullMontyDevelopment/DataPadPlusPlus/blob/main/docs/architecture/security-and-safety.md). DataPad++ remains pre-release and is not suitable for production workloads.

DataPad++ handles connection details, local workspace data, and potentially sensitive query results. Security and safety should stay visible in the product, not hidden in implementation details.

## User-Facing Principles

- Make the active environment visible.
- Make read-only state obvious.
- Explain disabled actions.
- Preview destructive or administrative operations.
- Redact secrets in logs, messages, diagnostics, and exports.
- Avoid writing raw secrets to workspace files.
- Keep production workflows slower and more deliberate than local workflows.

## Secrets

Connection secrets should use desktop-safe storage where available.

Normal workspace data should store references or non-secret metadata, not raw passwords, tokens, private keys, or connection strings containing credentials.

## Environments

Environments should carry risk context such as Local, QA, Stage, or Production.

High-risk environments should support stronger prompts and safe-mode behavior.

## Read-Only Mode

Read-only connections must block writes before execution.

This includes query execution, data edits, object actions, and operation execution paths.

## Guarded Operations

Dangerous actions should use operation previews.

A good preview shows:

- what will run
- which object is affected
- whether the action is destructive
- required permissions
- environment and read-only status
- confirmation text where needed

## Safe Live Edits

Live edits are acceptable only when the target is clear.

Examples:

- SQL rows require table and primary-key context.
- MongoDB documents require collection and document id.
- Redis key edits require an exact key.
- DynamoDB items require complete key conditions.
- Cassandra row edits require complete primary-key conditions.

If identity is incomplete, disable the action or return a preview plan.

## Reporting Security Issues

Do not include secrets, production connection strings, raw customer data, or private screenshots in public issues.

If a sensitive security issue is discovered, contact the repository owner privately rather than opening a public issue with exploit details.
