# Datastore Transfers

> **Pre-release:** Do not use DataPad++ for production transfers or restores. Test with isolated targets, compare counts and type checksums independently, and retain vendor-supported backups.

The staged dialog covers Import, Export, Backup, and Restore. It confirms object scope, format fidelity, destination, mappings/options, validation, warnings, and final execution. Imports fail on conflicts by default; DataPad++ does not silently overwrite, upsert, or guess schemas.

Transfers Center tracks progress, cancellation, retry state, warnings, native job identifiers, and completed artifacts. Local paths remain backend-owned, temporary files are promoted only after success, and resumable journals exclude credentials, queries, values, signed URIs, and sensitive paths.

Status is action-specific:

- **Live:** implemented execution path;
- **Experimental:** accessible with an explicit experimental boundary;
- **Plan only:** described/validated but not executed;
- **Unavailable:** no safe supported in-process or server API.

Result export, datastore data transfer, workspace backup, and datastore-native backup are separate workflows. The selected connection's runtime manifest is authoritative.

Complete guide and current boundaries: [Import, Export, Backup, And Restore Datastore Data](https://datapad-plus-plus.org/docs/native-datastore-transfers)
