**English** | [Polski](README.pl.md)

# 3ProxyUpdater

Installer releases of **3proxy-panel**, a Windows panel that configures and supervises a local
[3proxy](https://github.com/3proxy/3proxy). This repository holds only the releases and `latest.json`, the file
from which an installed panel learns about a new version.

**[Download the latest release](https://github.com/SammySamuel/3ProxyUpdater/releases/latest)**

## Requirements

- Windows 10 or 11, 64-bit
- Administrator rights

## Installation

1. Download `3proxy-panel-setup-<version>.exe` from the latest release.
2. Run it and follow the wizard (English or Polish).

The installer is signed with the author's own certificate, so Windows may show "Unknown publisher".

## Updates

Version 2.5.0.0 and later check for a new release when the panel opens. You can also use
**Help → Check for updates**. Nothing is installed without your consent. The download is verified (SHA-256 and
signature) before it runs.

**Install manually** (run the new installer over the existing installation, no uninstall needed) when:

- your version is older than 2.5.0.0: it has no updater. Do not uninstall it first, the uninstaller of versions up
  to 2.4.1.0 fails;
- the update check fails on a computer that reaches GitHub only through the panel's own 3proxy (fixed in 2.5.0.4).

Settings, the saved password and logs are kept.

## Network access

The update needs HTTPS access to `github.com`, `objects.githubusercontent.com` and
`release-assets.githubusercontent.com`.

## Third-party components

The package contains [3proxy](https://github.com/3proxy/3proxy), Qt / PySide6 (LGPL) and other components, each
under its own license.
