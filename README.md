# omarchy-quattro-scan

A comprehensive deep system scanner and security auditor for Omarchy Linux (Arch + Hyprland + Quickshell).

## Installation

The script is symlinked/installed at `~/.local/bin/omarchy-quattro-scan`.

## Usage

```bash
omarchy-quattro-scan              # Full scan (all sections)
omarchy-quattro-scan --security   # Security only
omarchy-quattro-scan --plugins    # Plugin GitHub sync only
omarchy-quattro-scan --flatpak    # Flatpak audit only
omarchy-quattro-scan --appimage   # AppImage audit only
omarchy-quattro-scan --firmware   # Firmware / fwupdmgr only
omarchy-quattro-scan --hygiene    # Disk hygiene only
omarchy-quattro-scan --threats    # Threat indicators only
omarchy-quattro-scan --ai-audit   # (v4) AI-powered audit of plugins/flatpaks/AppImages
omarchy-quattro-scan --help       # Show all flags
```

## Changelog

- **v3** — 8 sections: online, security (pacman-DB-verified SUID, hooks audit), hygiene,
  firmware (live fwupdmgr), threats, flatpak (remotes/perms/updates), appimage (SHA-256),
  plugins (GitHub upstream sync). Fixed all false positives from v1/v2.
- **v4** — AI-powered `--ai-audit` section using `agy --print` (Gemini 3.7 Flash) to
  autonomously audit plugin source code, flatpak permissions, and AppImage provenance.
