# Getting Started

> **Pre-release:** DataPad++ should not be used for production workloads. Start with a disposable, local, fixture-backed, or read-only target and keep independent backups.

1. Download a platform installer from [GitHub Releases](https://github.com/FullMontyDevelopment/DataPadPlusPlus/releases). Do not use GitHub's automatic source archives as installers.
2. Launch DataPad++ and review Settings, Plugins, Workspace + Backups, and the safety controls.
3. Create a clearly named connection, enable read-only mode where possible, and attach a low-risk environment.
4. Choose **Test Connection**, then save only after the target and warnings are correct.
5. Open Explorer, run a bounded read, inspect the result, and save useful work to the Library.

Connection health begins blank each session. It appears only after a manual test or real datastore operation supplies evidence; DataPad++ does not automatically test every saved connection at startup.

Complete guide: [First Launch Checklist](https://datapad-plus-plus.org/docs/first-launch)
