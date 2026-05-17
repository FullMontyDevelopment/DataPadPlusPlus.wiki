# Safety Guide

DataPad++ is designed for real datastores, including systems that may contain production data. Safety is built into the workflow so risky actions are visible before they happen.

## Start Read-Only

For important systems, create the connection as read-only first.

Read-only profiles block live edits and write-like operations before they are sent to the datastore.

Use read-only for:

- production databases
- shared staging systems
- customer data
- systems you are exploring for the first time

## Use Environments

Assign environments to connections and Library folders.

Recommended environment examples:

- Local
- Development
- QA
- Stage
- Production

Production or high-risk environments should use stronger confirmation settings.

## Understand Operation Previews

Some actions are shown as operation previews rather than being executed immediately.

Preview-first actions can include:

- dropping tables or collections
- deleting indexes
- changing schema
- backup and restore operations
- costly cloud operations
- profiling operations that execute the query

Review the generated SQL, command, or API request before continuing.

## Safe Live Edits

DataPad++ can allow live edits only when the target is unambiguous.

Examples:

- a SQL row with table and primary-key context
- a MongoDB document with collection and document id
- a Redis key with an exact key name
- a DynamoDB item with complete key values
- a Cassandra row with complete primary-key conditions

If the app cannot identify the target safely, it should disable the action or show a preview instead.

## Confirmation Prompts

You may see confirmation prompts for:

- production-like environments
- high-risk operations
- destructive actions
- operations that may scan or touch a lot of data
- actions blocked by policy unless explicitly confirmed

Read the prompt carefully. It should explain what will happen.

## Secrets

Avoid putting secrets in:

- query text
- notes
- Library item names
- screenshots
- issue reports
- exported plain files

DataPad++ should store secret values in desktop-safe storage where available and keep normal workspace files free of raw passwords or tokens.

## Messages And Disabled Reasons

When an action is unavailable, DataPad++ should explain why.

Common reasons:

- connection is read-only
- environment requires confirmation
- adapter does not support the action yet
- current account lacks permission
- selected object is not specific enough
- command is disabled for safety

Use these messages to decide whether to change permissions, switch environments, or use a safer workflow.
