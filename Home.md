# PUSH — Proactive Update Scheduling Helper

PUSH is a macOS update enforcement tool for Jamf-managed environments. It nudges users to install required macOS updates through a series of escalating UI prompts, from friendly toasts to hard blocks when deadlines pass.

## What PUSH Does

- Detects available macOS updates automatically via Apple's native tools
- Shows users a friendly notification (toast) every hour
- Shows a daily soft nudge popup requesting they update
- Escalates to a hard block when the deadline passes or deferrals are exhausted
- Downloads major upgrades using mist-cli for reliability
- Reports compliance status back to Jamf Pro

## Quick Navigation

| Page | Description |
|------|-------------|
| [[Installation]] | Building, packaging, and deploying PUSH |
| [[Configuration]] | Full config.yaml reference |
| [[User-Experience]] | All popup states with screenshots |
| [[CLI-Reference]] | Every command explained |
| [[Apple-Silicon-Setup]] | Keychain password configuration |
| [[Jamf-Integration]] | EA, smart groups, post-install scripts |
| [[Troubleshooting]] | Common issues and log reading |

## How It Works

```
LaunchDaemon fires every 1 hour
         ↓
Detect update via mdmclient + softwareupdate
         ↓
First detection → softNudge + set deadline
         ↓
Every hour → toast notification
Every day  → softNudge popup
         ↓
User clicks "Begin Upgrade"
         ↓
Preflight: disk space, battery, network
         ↓
mist-cli download (major) or softwareupdate (minor)
         ↓
startosinstall → machine reboots → upgrade complete
         ↓
jamf recon → EA updated → marked compliant
```

## Requirements

- macOS 13.0 Ventura or later
- Jamf Pro (recommended)
- mist-cli 2.2+ for major upgrades
- Xcode 15+ to build from source
