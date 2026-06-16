# Configuration

PUSH reads its policy from `/Library/Management/PUSH/config.yaml`. Edit it directly with `vim`/`nano`, or via `push-cli config set`.

This page documents every config section. For runtime state (deferral counts, deadlines, install progress), see `state.json` — that's runtime data, not policy.

## Quick reference

```bash
# View entire config
sudo push-cli config show

# Get one key
sudo push-cli config get update.targetVersion

# Set one key
sudo push-cli config set update.targetVersion "26.4.1"

# Validate the file
sudo push-cli config validate
```

## update — version targeting

```yaml
update:
  targetVersion: ""              # Required. Set to enforce this version (e.g. "26.4.1")
  deadline: ""                   # Auto-calculated. Override with ISO 8601: "2026-05-15T17:00:00Z"
  maxDeferrals: 5                # Default. Overridden by auto.minorMaxDeferrals/majorMaxDeferrals
  toastIntervalSeconds: 3600     # 1 hour between toasts
  nudgeIntervalSeconds: 86400    # 24 hours between soft nudges
  requirePasswordOnAppleSilicon: true  # Apple Silicon needs creds for major upgrade
```

**`targetVersion`** — the version PUSH considers compliant. Macs at or above this are compliant. Macs below are non-compliant and get the nudge cycle.

**`deadline`** — When the deadline passes, PUSH transitions from "polite nudges" to "forced install." Leave empty to use auto-calculated deadlines from the `auto:` section.

## auto — detection and deadlines

```yaml
auto:
  enabled: true
  intervalSeconds: 3600          # LaunchDaemon runs auto-check every hour
  
  # Deadline rules
  minorDeadlineDays: 5           # Days from first detection until deadline (minor)
  majorDeadlineDays: 7           # Days from first detection until deadline (major)
  minorMaxDeferrals: 5
  majorMaxDeferrals: 7
  
  # Forced install behavior
  autoInstallAfterDeadline: true # Force install when deadline passes
  skipDuringMeetings: true       # Skip forced install during active screen-share
  
  # Update filtering
  minorOnly: false               # If true, never offer major upgrades
  skipBetas: true                # Ignore beta/RC builds
  # skipVersions: ["15.3.1"]     # Skip specific buggy versions
  
  # Auto-install non-system updates (Safari, XProtect, etc.)
  autoInstallExtras: true        # No nudges, just install in background
  
  # Admin webhooks
  adminWebhookURL: ""            # Slack/Teams webhook for first-detection alerts
  notifyAdminOnDetection: false
  notifyOnInstallComplete: false
```

**Deadline math:** First time PUSH detects a non-compliant Mac, it stamps the deadline as `today + minorDeadlineDays` (or `majorDeadlineDays` if a major upgrade is available). Once stamped, the deadline is locked — re-detection doesn't reset it.

**`skipDuringMeetings`** suppresses both nudges AND post-deadline forced installs during active screen-share (detected via `screencapture` background processes). Once screen-share ends, the next auto-check picks up where it left off.

## ui — popup messaging

```yaml
ui:
  appName: "Software Update Required"
  
  # Headline messages
  majorMessage: "A major macOS upgrade is required to keep your Mac secure."
  minorMessage: "A security update is available for your Mac."
  
  # Deadline messaging
  deadlineMessage: "Your Mac must be updated immediately.\n\nSave your work and click Install Now to begin. The update takes 45–60 minutes."
  
  # Branding
  accentColor: "#0A84FF"          # Hex color for buttons/accents
  orgName: "Forcepoint"           # Shown in popup title and reports
  iconPath: ""                    # Custom icon (default: macOS Software Update icon)
  
  # Date picker behavior
  allowScheduling: true           # Show "Schedule" button in soft nudge
  schedulingMaxDays: 7            # Max days user can schedule out (capped at deadline)
  
  # Deferral reasons (optional)
  requireDeferralReason: false    # If true, ask user why they're deferring
```

## toast — notification banner

```yaml
toast:
  position: "topRight"            # topRight, topLeft, bottomRight, bottomLeft
  width: 420
  message: ""                     # Custom toast message; empty = use default from ui.minorMessage
  durationSeconds: 8              # How long the toast stays on screen
```

## schedule — when to show UI

```yaml
schedule:
  alertStartHour: 8               # 24h format. Don't show nudges before this hour
  alertEndHour: 18                # Don't show nudges after this hour
  skipWeekends: true              # No nudges Sat/Sun
  skipDuringMeetings: true        # Suppress nudges during screen-share
  
  # Holiday calendar (optional)
  holidayDates: []                # ["2026-12-25", "2026-12-26"] — no nudges these days
```

**Important:** `schedule` only affects NUDGES (toasts and soft-nudge popups). Post-deadline forced installs ignore the schedule by default — the deadline IS the schedule.

## preflight — install pre-checks

```yaml
preflight:
  minDiskSpaceGB: 40              # Minimum free space before install starts
  minBatteryPercent: 0            # 0 = disabled. 50 = require battery ≥ 50% if on battery
  requireACPower: false           # If true, refuse to install on battery
  requireWiFi: false              # If true, refuse on Ethernet (rare)
```

If preflight fails, PUSH shows an error popup with the specific reason ("Need 40GB free, have 8GB available") and waits for the user to remediate.

## jamf — Jamf Pro integration

```yaml
jamf:
  url: ""                         # https://yourtenant.jamfcloud.com
  binaryPath: "/usr/local/bin/jamf"
  eaName: "PUSH — OS Update Compliance EA"   # Must match name in Jamf web UI
  reportEAAfterCheck: true        # Run `jamf recon` after every auto-check
  reconAfterUpgrade: true         # Run `jamf recon` immediately after successful upgrade
```

**`reportEAAfterCheck: true`** is the default. PUSH triggers `jamf recon` after each auto-check, which causes Jamf to re-collect the EA value. The EA itself is a script-type EA in Jamf that reads PUSH's `state.json`.

## compliance — wallpaper switching

```yaml
compliance:
  wallpaperEnabled: true          # Default in pilot builds
  
  # Image paths (must exist for wallpaper to apply)
  compliantWallpaper:    "/Library/Management/PUSH/Compliance-Background/compliant.jpg"
  nonCompliantWallpaper: "/Library/Management/PUSH/Compliance-Background/non-compliant.jpg"
  
  # Display settings
  wallpaperBackgroundColor: "020C19"  # Hex (no #) — fills letterbox if wallpaper doesn't fit
  wallpaperScale: "fit"           # fit, fill, stretch, center
  
  # desktoppr binary (lazy-installed)
  desktopprPath:    "/usr/local/bin/desktoppr"
  desktopprPkgPath: "/Library/Management/PUSH/Compliance-Background/desktoppr.pkg"
```

PUSH only applies wallpaper transitions on STATE CHANGES, not every auto-check. State is tracked in `state.json` as `lastAppliedWallpaperState`. Manual `push-cli wallpaper apply <state>` commands always fire regardless.

Convenience verbs:
```bash
sudo push-cli wallpaper enable      # Set compliance.wallpaperEnabled = true
sudo push-cli wallpaper disable     # Set compliance.wallpaperEnabled = false
```

## uptime — reboot reminders

```yaml
uptime:
  enabled: false                  # Default off — opt-in feature
  
  # Two-phase thresholds (in days)
  warningThresholdDays: 14        # Show warning popup when uptime exceeds this
  forceThresholdDays: 21          # Show forced reboot timer when uptime exceeds this
  maxDeferrals: 3                 # Deferrals allowed before force phase
  promptIntervalDays: 1           # Days between warning prompts after Later
  
  # Force timer behavior
  forceTimerSeconds: 600          # 10-minute countdown before auto-reboot
  
  # Skip conditions
  skipDuringMeeting: true         # Delay force restart during meeting/screen-share
```

When enabled:
- **Below warningThresholdDays:** silent
- **warningThresholdDays to forceThresholdDays:** soft popup asking user to restart
- **User clicks Later:** next prompt is delayed by `promptIntervalDays`
- **Deferrals exhausted or forceThresholdDays reached:** modal with countdown — auto-reboots when timer hits zero

The uptime check runs during `auto-check` even when macOS is already current. If an OS update is pending, PUSH skips the separate uptime reminder because the update install will handle the reboot.

Useful commands:
```bash
sudo push-cli reboot status
sudo push-cli reboot check
sudo push-cli reboot reset
sudo push-cli reboot nudge
```

## How config keys are read

`push-cli config get` reads from disk every time. There's no caching, so changes take effect immediately on the next auto-check.

`push-cli config set` rewrites the entire YAML file with the new value. Comments and ordering are preserved. If you edit by hand and break the syntax, `config validate` will tell you exactly which line is wrong.

## Migrating from older configs

If you upgrade from a pre-v1.1 build, the new pkg's postinstall preserves your existing `config.yaml`. New keys (`compliance:`, `uptime:`) won't appear automatically — but PUSH treats their absence as defaults (`wallpaperEnabled: false`, `uptime.enabled: false`).

To get the new keys with their default values, copy them from the bundled `config.yaml`:
```bash
# View the version that ships with the pkg
cat /Library/Management/PUSH/config.yaml.bundled    # Created by postinstall as a reference
```

Or just use `config set`:
```bash
sudo push-cli config set compliance.wallpaperEnabled true
sudo push-cli config set uptime.enabled true
sudo push-cli config set uptime.warningThresholdDays 14
sudo push-cli config set uptime.forceThresholdDays 21
sudo push-cli config set uptime.promptIntervalDays 1
sudo push-cli config set uptime.maxDeferrals 3
```
