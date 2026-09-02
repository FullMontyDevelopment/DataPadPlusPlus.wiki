# Safety Guide

> **DataPad++ is pre-release software and must not be used for production workloads.** Guardrails reduce common mistakes but cannot eliminate unknown defects, incorrect operations, service disruption, or data loss. Begin with disposable, local, or read-only systems and keep independent backups.

## Before Connecting

- Use the least-privileged datastore account available.
- Mark important profiles read-only.
- Attach an environment with an unmistakable name, color, and risk policy.
- Test connectivity and begin with bounded reads.

## Before Changing Data

DataPad++ requires stable identity such as a primary key, document id, complete partition/shard key, concurrency token, or concrete cache key. It also checks read-only posture, environment confirmation, Safe Mode, permissions, and execution locks.

Review every generated SQL statement, API request, transfer destination, overwrite/conflict policy, and restore target. A Live capability label means the execution path exists; it does not mean production-ready.

## Protect Secrets

Keep passwords, tokens, connection strings, queries, values, private paths, and signed URIs out of notes, screenshots, issue reports, and logs. Complete connection strings are opaque OS-vault secrets. Workspace export excludes secrets unless explicitly requested and encrypted.

Complete guide: [Safety Model](https://datapad-plus-plus.org/docs/safety-model)
