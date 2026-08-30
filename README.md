# omarchy-system-scan

A comprehensive deep system scanner, configuration validator, and security auditor for Omarchy Linux (Arch + Hyprland + Quickshell).

## Installation

The script is symlinked/installed at `~/.local/bin/omarchy-system-scan`.

## Usage

```bash
omarchy-system-scan              # Full scan (all 10 sections)
omarchy-system-scan --omarchy    # Omarchy base config & integrity only
omarchy-system-scan --security   # Security & permissions only
omarchy-system-scan --plugins    # Plugin GitHub sync only
omarchy-system-scan --flatpak    # Flatpak audit only
omarchy-system-scan --appimage   # AppImage audit only
omarchy-system-scan --firmware   # Firmware / fwupdmgr only
omarchy-system-scan --hygiene    # Disk hygiene only
omarchy-system-scan --threats    # Threat indicators only
omarchy-system-scan --ai-audit   # (v5) AI-powered audit of plugins/flatpaks/AppImages
omarchy-system-scan --help       # Show all flags
```

## Changelog

- **v5** — Renamed to `omarchy-system-scan`. Added Section 8: **Omarchy Base Configuration & System Integrity** (validates user Hyprland configs vs base install defaults, live `hyprctl configerrors`, monitor scaling consistency, `shell.json` plugin registration verification, conflicting daemon detection, and theme hook executable permissions).
- **v4** — AI-powered `--ai-audit` section using `agy --print` (Gemini 3.7 Flash) to autonomously audit plugin source code, flatpak permissions, and AppImage provenance.
- **v3** — 8 sections: online, security (pacman-DB-verified SUID, hooks audit), hygiene, firmware (live fwupdmgr), threats, flatpak (remotes/perms/updates), appimage (SHA-256), plugins (GitHub upstream sync). Fixed all false positives from v1/v2.
