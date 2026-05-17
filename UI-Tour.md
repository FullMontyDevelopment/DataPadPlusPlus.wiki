# UI Tour

This page walks through the main areas of the DataPad++ interface.

## Activity Bar

The activity bar is the vertical strip on the left side of the app.

Use it to switch between major areas:

- **Connections**: create, edit, test, group, and open datastore connections.
- **Library**: save and organize queries, scripts, notes, snippets, bookmarks, and snapshots.
- **Environments**: manage Local, QA, Stage, Production, and other environment profiles.
- **Settings**: configure app-level preferences.

Some features are opened from context menus rather than permanent activity-bar buttons. For example, Explorer opens from a connection or object instead of taking a permanent top-level slot.

## Connections Panel

The Connections panel lists saved datastore profiles.

From here you can:

- search connections
- group by environment, type, or no grouping
- expand a connection to see datastore-specific child items
- right-click a connection for actions
- open a new query
- open Explorer
- edit the connection
- refresh object lists

Child items should use a hand cursor and subtle hover styling when they can open a scoped query.

## Editor Tabs

The central work area uses tabs.

Tabs can represent:

- raw query editors
- visual query builders
- Explorer views
- Redis key browser views
- Library items

Tabs may show icons for the datastore type and state indicators for running, error, or unsaved changes.

## Query Toolbar

The toolbar above a query tab contains common actions.

Typical actions include:

- Run
- stop or cancel where supported
- switch between builder and raw query views
- switch between Redis key browser and Redis console
- save the tab
- open contextual settings or details

For builder-capable tabs, the toolbar can show:

- Builder and Raw
- Builder only
- Raw only

For datastores without a builder, the toolbar stays focused on the raw editor.

## Explorer Tabs

Explorer tabs show datastore metadata in the main editor area. They should behave like other work tabs, but they are not saveable.

Use Explorer to inspect objects before querying them. Select an object to see available actions, or use right-click menus for more options.

## Results Panel

The bottom panel contains:

- **Results**: the main data result.
- **Messages**: errors, warnings, notices, and runtime messages.
- **Query History**: recent executions for the current tab.
- **Details**: extra metadata and diagnostics.

The results footer shows concise status such as document count and runtime.

## Right-Side Drawers And Dialogs

DataPad++ uses drawers and dialogs for tasks that need forms or previews:

- editing a connection
- creating or cloning an environment
- choosing a save destination
- previewing an operation
- confirming a risky action

Opening a query should not automatically open the connection profile drawer. Connection editing is an explicit action.

## Context Menus

Right-click menus are important in DataPad++.

Use them on:

- connections
- tables
- views
- collections
- Redis keys
- Library folders and files
- result fields
- query tabs

Menus should only show actions that make sense for the selected item.
