# Library

The Library is the place to keep reusable work inside DataPad++.

Use it for:

- queries
- scripts
- snippets
- notes
- bookmarks
- snapshots

## Why Use The Library

The Library helps you keep datastore work organized by project, team, environment, or investigation.

Instead of leaving useful queries in temporary tabs, save them into folders so they can be reopened later.

## Folders

Library folders can be nested.

You can:

- create folders
- create child folders
- rename folders
- delete folders
- drag files or folders into other folders
- move files or folders back to the root

When dragging an item, DataPad++ should show a thin drop line or target hint so it is clear where the item will move.

## Saving A Query

When you save a query or script, DataPad++ asks where it should go:

- **Library**: save inside the workspace Library.
- **Local File**: open the system save dialog and save directly to your machine.

The item type is inferred from the tab being saved. You should not need to manually choose whether something is a query or script in normal use.

## Recents

The Library can show recently used files and tabs.

Recents are useful when you want to reopen work without navigating the folder tree.

## Environments In The Library

Folders and files can be assigned an environment.

Environment inheritance follows the closest parent:

1. If the file has an environment, use that.
2. Otherwise, use the nearest parent folder with an environment.
3. Otherwise, use the active/default environment.

Example:

- `Production` folder has the Production environment.
- `Reporting` child folder has the QA environment.
- A query inside `Reporting` inherits QA because it is closer than Production.

Subtle environment color styling helps show which environment is being applied.

## Opening Library Items

Opening a Library query or script creates or focuses a tab for that item.

DataPad++ should avoid opening duplicate tabs for the same Library file. If the item is already open, the app should navigate back to the existing tab.

## Deleting Library Items

Deleting a folder removes its descendants. DataPad++ should ask for confirmation before destructive Library changes.

If an open tab points to a deleted Library item, it should become an unsaved tab rather than silently pointing to a missing file.
