# Releases And Downloads

DataPad++ desktop releases are published on GitHub.

Open the [Releases page](https://github.com/FullMontyDevelopment/DataPadPlusPlus/releases) and choose the latest version.

## Which File Should I Download?

Download the platform-specific app artifact, not the source-code archive.

Common assets:

- Windows: `.exe` installer or `.msi` installer.
- Linux: `.deb`, `.rpm`, AppImage, or tarred executable.
- macOS Apple Silicon: `.dmg` or app bundle artifact.

GitHub automatically adds:

- `Source code (zip)`
- `Source code (tar.gz)`

Those source-code archives are normal, but they are not the installable app.

## Windows

Prefer the `.exe` installer unless you specifically need MSI deployment.

Windows signing may evolve over time. If Windows warns about an unknown publisher on an early build, review the release notes and make sure you downloaded the artifact from the official repository.

## Linux

Choose the package that matches your distribution:

- Debian or Ubuntu: `.deb`
- Fedora, RHEL, or compatible systems: `.rpm`
- Portable option: AppImage

You may need to mark AppImage files executable before launching them.

## macOS

Use the Apple Silicon build on Apple Silicon Macs.

macOS Intel builds are temporarily disabled until a reliable runner is available.

Unsigned internal builds may require extra confirmation from macOS Gatekeeper.

## Release Quality

Releases are created as drafts first so installer artifacts can be reviewed and smoke-tested before publication.

If a release only shows source-code archives and no installer or package assets, the release workflow likely failed before artifact upload.

## Reporting Release Problems

When reporting a release issue, include:

- DataPad++ version
- operating system
- downloaded asset name
- whether the app installed, launched, or failed during startup
- any visible error message
