# PUSH — Proactive Update Scheduling Helper

PUSH is a macOS update enforcement tool for Jamf-managed environments. It detects available macOS updates, nudges users to install them through escalating UI prompts, and triggers forced installs when deadlines pass — all while reporting compliance state back to Jamf for fleet-wide visibility.

**Current status:** v1.1 pilot-ready (May 2026). End-to-end verified on Apple Silicon VMs upgrading 15.0 → 26.4.1.

## What PUSH does

- **Detects updates** automatically via Apple's `mdmclient` and `softwareupdate`
- **Nudges users** with hourly toasts and daily soft-nudge popups within the configured alert window
- **Lets users schedule** their own install time, capped at the deadline
- **Forces install** silently when the deadline passes (mist-cli + startosinstall)
- **Captures end-user password** during soft-nudge engagement (no admin password sharing required)
- **Switches desktop wallpaper** when Macs fall in or out of compliance
- **Monitors uptime** and sends reboot reminders for Macs that stay up too long
- **Reports to Jamf** via Extension Attributes after every check, with auto-recon

## Quick navigation

| Page | Description |
| --- | --- |
| [Installation](Installation) | Building, packaging, and deploying PUSH |
| [Configuration](Configuration) | Full config.yaml reference |
| [User-Experience](User-Experience) | All popup states with screenshots |
| [CLI-Reference](CLI-Reference) | Every command explained |
| [Apple-Silicon-Setup](Apple-Silicon-Setup) | Keychain password configuration |
| [Jamf-Integration](Jamf-Integration) | EA, Smart Groups, automation scripts |
| [Troubleshooting](Troubleshooting) | Common issues and log reading |

## How it works

```
LaunchDaemon fires (every 1h)
    ↓
auto-check runs
    ↓
reboot/uptime policy evaluates
    ↓
Over threshold and no update install pending?
    YES → show restart reminder or forced countdown
    NO  → continue update lifecycle
    ↓
mdmclient + softwareupdate detect updates
    ↓
First detection?
    YES → set deadline (5d minor / 7d major), show softNudge
    NO  → continue lifecycle
    ↓
Within alert window (default 8am–6pm, weekdays)?
    NO  → quiet mode (Jamf EA still updates)
    YES → continue
    ↓
Past deadline?
    YES → forced install (silent, mist-cli + startosinstall)
          ↓ (skipped if user is in active screen-share)
    NO  → toast every hour, soft nudge once per day
    ↓
User engages soft nudge:
    "Begin Upgrade"     → preflight → install
    "Schedule"          → date picker (capped at deadline)
    "Later"             → deferral counted, schedule continues
    ↓
Install starts
    ↓
caffeinate prevents sleep
    ↓
mist-cli download (major) OR softwareupdate (minor)
    ↓
startosinstall → reboot
    ↓
Mac comes back at target version
    ↓
Next auto-check → jamf recon → EA shows "Compliant"
    ↓
Wallpaper transitions to compliant background
```

## Requirements

- macOS 13.0 Ventura or later
- Apple Silicon (Intel currently untested)
- Jamf Pro (recommended for fleet visibility)
- mist-cli 2.2+ (bundled in deployment .pkg, lazy-installed at first use)
- desktoppr (bundled, lazy-installed if wallpaper switching is enabled)
- Xcode 15+ to build from source

## Repository structure

The repo contains four related top-level folders:

| Folder | Purpose |
|---|---|
| `push-cli/`, `push-ui/` | Swift source for the daemon and UI app |
| `PUSH-deployment-fixed/` | Package builder — produces the installable .pkg |
| `jamf-setup/` | Automation script that creates the EA and Smart Groups in Jamf |
| `jamf-ea-fix/` | Automation script that updates existing EA scripts in Jamf |

## Acknowledgements

Built on the shoulders of the Mac Admins community. Real thanks to the people behind:
- **mist-cli** by Nindi Gill
- **desktoppr** by Armin Briegel
- **SOFA** by Mac Admins Open Source
- **nudge** by Erik Gomez and contributors
- **super (S.U.P.E.R.M.A.N.)** by Kevin M. White
