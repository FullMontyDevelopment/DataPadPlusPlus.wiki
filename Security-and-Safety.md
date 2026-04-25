# Security And Safety

Universality is built for workflows that may touch live credentials and important systems. Security and safety are part of the product architecture, not follow-up polish.

## Secret Handling

Preferred behavior:

- store secret values in the OS credential store or keychain where available
- keep only secret references in normal workspace persistence
- redact secret values in logs, previews, diagnostics, and exports by default
- require explicit user intent before exporting anything sensitive

## Environment Risk

Environments carry visible risk context:

- local and development environments use normal workflow defaults
- QA, UAT, and staging environments can increase awareness
- production environments should use persistent warning state, stricter confirmation, and safe mode where appropriate

The active environment should remain visible across connection, explorer, editor, result, and diagnostics surfaces.

## Guardrails

Guardrails are policy-driven and connection-aware:

- read-only profiles block writes before execution
- high-risk environments can require confirmation
- destructive-looking queries and admin operations surface warnings or block
- unresolved variables prevent unsafe connection and execution paths
- large results and long-running operations should warn, page, stream, or provide cancellation where supported
- preview-only adapter operations should identify themselves clearly

## Desktop Protection

The desktop layer is expected to support:

- local workspace locking
- optional OS credential integration
- encrypted workspace bundles
- privileged native operations behind Tauri commands
- clear separation between UI code and native services

## Production Caution

Universality is early-stage. Use read-only profiles for production systems unless you are deliberately testing guarded mutation workflows. Review generated operation plans and warnings before running queries against important data.

## Tracked Dependency Note

The repository tracks a moderate `dompurify` advisory through the Monaco editor dependency chain. The project should wait for a compatible upstream Monaco fix instead of using forced audit changes that downgrade or destabilize the editor stack.
