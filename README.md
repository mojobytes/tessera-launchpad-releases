# Tessera Launchpad — Releases

Downloads for **Tessera Launchpad**, the cross-platform desktop wizard
that deploys the [Tessera](https://github.com/MojoBytes) ecosystem in
minutes (compose for local / dev, cloud providers later).

## Download

Get the latest installer for your platform from the **[Releases](https://github.com/MojoBytes/tessera-launchpad-releases/releases)** page:

| Platform | File |
|---|---|
| macOS (Universal — Intel + Apple Silicon) | `Tessera Launchpad_<version>_universal.dmg` |
| Windows 10/11 (x86_64) | `Tessera Launchpad_<version>_x64-setup.exe` |
| Linux (Debian / Ubuntu) | `tessera-launchpad_<version>_amd64.deb` |
| Linux (universal AppImage) | `tessera-launchpad_<version>_amd64.AppImage` |
| Linux (Fedora / RHEL) | `tessera-launchpad-<version>-1.x86_64.rpm` |

> **macOS users**: until app notarisation is wired, you may see a
> Gatekeeper warning on first launch. Right-click the app and pick
> "Open" once to bypass it. This will be fixed in a future release.
>
> **Windows users**: until code signing is wired, SmartScreen may
> warn "Windows protected your PC". Click "More info" → "Run anyway".

## What this repo is

This repo is the **public CDN** for Tessera Launchpad binaries. It
holds GitHub Releases only; the source code lives in a separate
private repository and is built by CI on every tagged version.

## Issues and support

Bug reports and feature requests: <https://github.com/MojoBytes/tessera-launchpad-releases/issues>

## License

The Tessera Launchpad binaries are distributed under a proprietary
license. By downloading and using them you agree to the terms shipped
inside the installer.
