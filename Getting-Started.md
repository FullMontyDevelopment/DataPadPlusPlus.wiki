# Getting Started

This page is for people who want to use DataPad++, not build it from source.

## 1. Download DataPad++

Open the [DataPad++ Releases page](https://github.com/FullMontyDevelopment/DataPadPlusPlus/releases) and choose the latest release.

Look for platform-specific assets:

- Windows: `.exe` installer or `.msi` installer.
- Linux: `.deb`, `.rpm`, or AppImage.
- macOS Apple Silicon: `.dmg` or app bundle artifact.

GitHub also shows automatic files named "Source code (zip)" and "Source code (tar.gz)". Those are only source archives. They are not the desktop app installers.

## 2. Install And Launch

Install the artifact for your platform, then open DataPad++.

On first launch, you should see the workbench with the Connections area available from the left activity bar.

If the app opens without any connections, start by creating one connection profile.

## 3. Create Your First Connection

1. Open **Connections** from the left activity bar.
2. Choose **Create Connection**.
3. Select the datastore type, such as SQLite, MongoDB, PostgreSQL, Redis, or SQL Server.
4. Choose the connection method.
   - For local files, choose or create the file path.
   - For server databases, enter host, port, database, and credentials.
   - For engines that support it, paste a connection string.
5. Choose **Test Connection**.
6. If the test succeeds, choose **Save**.

DataPad++ does not add a new connection until you explicitly save it.

## 4. Explore The Datastore

After saving a connection:

1. Right-click the connection and choose **Open Explorer**, or double-click it where Explorer is supported.
2. Browse the datastore tree.
3. Expand tables, collections, key groups, indexes, or other objects depending on the datastore.
4. Use right-click actions on objects to open scoped query tabs.

## 5. Open A Query

Open a query from a connection or from a specific object.

Examples:

- Right-click a SQL table and open a query for that table.
- Open a MongoDB collection into the Mongo find builder.
- Open a Redis connection into the Redis key browser.
- Open a search index into the search query experience.

The query tab appears in the main editor area. If the datastore has a visual builder, use the toolbar to switch between Builder, Raw, or both side by side.

## 6. Review Results

Results appear in the bottom panel.

Use the tabs there to switch between:

- Results
- Messages
- Query History
- Details

The available result views depend on the datastore and the query result. SQL data usually appears as a table. MongoDB and JSON-like payloads appear as expandable document rows. Redis keys appear in a type-aware key-value view.

## 7. Save Useful Work

When you save a query or script, DataPad++ can save it to:

- the built-in **Library**
- a local file on your machine

The Library supports folders, nested folders, recents, environment inheritance, and saved queries or notes.

## 8. Use Read-Only For Production First

When connecting to important systems, start with a read-only connection profile. DataPad++ includes safety prompts, but read-only is the clearest way to prevent accidental writes while you are learning the app.

See [Safety Guide](Safety-Guide) for details.
