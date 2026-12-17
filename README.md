# HELIX AI Next

**Desktop application for HELIX workflows.**

This repository hosts official HELIX AI Next installers, update packages, and release notes for Windows and macOS.

> **Current channel:** Early testing / alpha  
> **Latest version:** [0.2.0-alpha.2](https://github.com/RAZ-AR/hai-next-releases/releases/tag/v0.2.0-alpha.2)

## Download

Get the latest build from **[GitHub Releases](https://github.com/RAZ-AR/hai-next-releases/releases/latest)**.

| Platform | Package | Download |
|---|---|---|
| macOS · Apple Silicon (M1–M5) | DMG · ARM64 | [Download](https://github.com/RAZ-AR/hai-next-releases/releases/latest/download/HELIX-AI-Next-0.2.0-alpha.2-arm64.dmg) |
| macOS · Intel | DMG · x64 | [Download](https://github.com/RAZ-AR/hai-next-releases/releases/latest/download/HELIX-AI-Next-0.2.0-alpha.2-x64.dmg) |
| Windows | EXE installer | [Download](https://github.com/RAZ-AR/hai-next-releases/releases/latest/download/HELIX-AI-Next-Setup-0.2.0-alpha.2.exe) |

If a direct download link stops working after a version change, open the [Releases page](https://github.com/RAZ-AR/hai-next-releases/releases/latest) and choose the appropriate file from the latest release.

## Install

### macOS

**Option 1 — Installer**

1. Download the DMG for your Mac:
   - Apple Silicon: ARM64
   - Intel: x64
2. Open the downloaded DMG.
3. Follow the installer instructions.

**Option 2 — Terminal**

Run the official installation script:

```bash
curl -fsSL https://github.com/RAZ-AR/hai-next-releases/releases/latest/download/install-mac.sh | bash
```

### Windows

**Option 1 — Installer**

1. Download `HELIX-AI-Next-Setup-0.2.0-alpha.2.exe`.
2. Run the installer and follow the on-screen instructions.
3. If Windows SmartScreen displays a warning, review the publisher and file before choosing **More info → Run anyway**. Only proceed if you trust the source.

**Option 2 — PowerShell**

Open PowerShell and run:

```powershell
irm https://github.com/RAZ-AR/hai-next-releases/releases/latest/download/install-win.ps1 | iex
```

## Important

- This is an **early testing build**. You may encounter bugs or incomplete functionality.
- The current release is designed to install alongside the existing HELIX AI application and **does not replace or modify it**.
- Keep your existing HELIX AI installation until you have verified that HELIX AI Next works as expected.
- Download installers only from this repository's official [Releases](https://github.com/RAZ-AR/hai-next-releases/releases) page.

## What's new

See the [changelog](CHANGELOG.md) for a version-by-version history, or open the [latest release notes](https://github.com/RAZ-AR/hai-next-releases/releases/latest) for downloads and installation details.

## Updates

When a new version is published, its release notes and installers will appear on the [Releases page](https://github.com/RAZ-AR/hai-next-releases/releases). If automatic updates are enabled in your installed build, follow the in-app update prompt.

## Support

For issues with installation or application behavior, open a [GitHub Issue](https://github.com/RAZ-AR/hai-next-releases/issues) and include:

- Your operating system and version
- Your device architecture (Apple Silicon / Intel / Windows)
- The HELIX AI Next version
- A short description of the problem and steps to reproduce it

---

*HELIX AI Next — official release distribution.*
