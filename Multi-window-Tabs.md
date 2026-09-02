# Experimental Multi-window Tabs

Multi-window Tabs is a desktop-only experimental plugin, disabled by default. It creates native editor windows that share one DataPad++ backend, workspace, lock state, environments, and application identity.

Enable it under **Settings → Plugins**, then use:

- **Move to New Window**;
- **Move to Window…**;
- **Move to Main Window**.

Cross-window dragging is available only on platforms where WebView drag, cancel, file-drop, display scaling, and multi-monitor checks pass. The Move commands remain the accessible reliable path.

The main window retains Explorer and administrative surfaces. Eligible query, object, structure, metrics, test, and search tabs can move after their drafts flush. Running or queued work blocks movement, and failed window creation leaves the tab at its source.

Closing an editor window reattaches its tabs to main. Closing main coordinates application shutdown. Workspace switching restores the selected workspace's window ownership and geometry.

Complete guide: [Move Tabs Between Windows](https://datapad-plus-plus.org/docs/multi-window-tabs)
