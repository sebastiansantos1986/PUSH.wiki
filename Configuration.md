# Configuration

The config file lives at `/Library/Management/PUSH/config.yaml`. It is created automatically when the pkg is installed and can be customized via Jamf post-install script or the `push-cli config set` command.

---

## View & Edit Config

```bash
# Show full config
push-cli config show

# Get a specific value
push-cli config get schedule.alertStartHour

# Set a value
sudo push-cli config set schedule.alertStartHour 9

# Validate config
push-cli config validate
```

---

## Full Reference

### `update` — Update Settings

```yaml
update:
  targetVersion: ""                    # Set automatically by auto-check
  macOSName: "macOS"                   # Set automatically (e.g. "macOS Tahoe")
  releaseType: "major"                 # "major" or "minor" — set automatically
  deadline: ""                         # ISO8601 date — set automatically
  maxDeferrals: 3                      # Max times user can defer
  toastIntervalSeconds: 3600           # Toast every 1 hour
  nudgeIntervalSeconds: 86400          # Nudge once per day (24 hours)
  silentInstallAfterDeadline: false    # Install silently when deadline passes
  forceRestartAfterInstall: false      # Force restart after minor update
  requirePasswordOnAppleSilicon: true  # Prompt for password on M-series Macs
  selfUpdateURL: ""                    # URL to check for PUSH updates
```

### `ui` — User Interface

```yaml
ui:
  appName: "Software Update Required"
  orgName: ""                          # Your org name (shown in some messages)
  logoPath: ""                         # Custom logo path (replaces app icon)
  accentColorHex: "#0A84FF"            # Button and accent color
  popupWidth: 540                      # Popup width in points
  itContactEmail: ""                   # Shown in error and hard block screens
  itContactPhone: ""
  helpURL: ""                          # Opens when user clicks help

  # Messages — supports \n for line breaks, - for bullet points
  majorMessage: "A major macOS upgrade is required..."
  minorMessage: "A security update is available..."
  deadlineMessage: "Your Mac must be updated immediately..."
  installingMessage: "Installation in progress..."
  alreadyUpToDateMessage: "Your Mac is running the required version."

  # Button labels
  installMajorButtonLabel: "Begin Upgrade"
  installMinorButtonLabel: "Install Now"
  deferButtonLabel: "Remind Me Later"

  requireDeferralReason: false         # Ask user why they're deferring
  hardBlockFullscreen: false           # Frost overlay covering all screens
```

### `toast` — Toast Notification

```yaml
toast:
  position: "topRight"                 # topRight, topLeft, bottomRight, bottomLeft
  width: 420
  screenMargin: 16
  cornerRadius: 16
  showCloseButton: true
  showDeferButton: true
  installButtonLabel: "Install Now"
  deferButtonLabel: "Later"
  soundName: "Funk"                    # macOS system sound name, or "" for silent
  message: ""                          # Custom body. Empty = default personalized message
                                       # Use \n for line breaks, - for bullets
```

### `schedule` — Alert Window

```yaml
schedule:
  alertStartHour: 8                    # Only show UI from 8am
  alertEndHour: 18                     # Only show UI until 6pm
  skipWeekends: true                   # No popups on Saturday/Sunday
  skipDuringMeetings: true             # Detect active camera/screen share
  skipOnVPN: false                     # Skip nudge/toast when on VPN
```

### `preflight` — Pre-Install Checks

```yaml
preflight:
  powerCheckTimeoutMinutes: 5          # How long to wait for AC power
  minDiskSpaceGB: 40                   # Minimum free space required
  diskSpaceLearnMoreURL: ""            # Custom URL for disk space help
  minBatteryPercent: 0                 # 0 = disabled
  checkNetworkReachability: true       # Ping Apple servers before download
  skipOnVPN: false                     # Skip install preflight on VPN
```

### `auto` — Auto Detection

```yaml
auto:
  enabled: true                        # Enable automatic update detection
  enforceMinimumMajorVersion: 0        # Force upgrade to this major version (0 = off)
  minorOnly: false                     # Only enforce minor updates
  skipBetas: true                      # Ignore beta/RC releases
  minorDeadlineDays: 5                 # Days until minor update deadline
  majorDeadlineDays: 30                # Days until major upgrade deadline
  minorMaxDeferrals: 5
  majorMaxDeferrals: 3
  adminWebhookURL: ""                  # POST compliance data here on detection
  notifyAdminOnDetection: false
  notifyOnDeadlineHit: true
  notifyOnDeferralExhausted: true
  notifyOnInstallComplete: true
```

### `jamf` — Jamf Integration

```yaml
jamf:
  url: ""                              # Jamf Pro URL (e.g. https://yourorg.jamfcloud.com)
  eaName: "OS Update Compliance"       # Extension Attribute name
  binaryPath: "/usr/local/bin/jamf"
  reportEAAfterCheck: true             # Update EA after every auto-check run
  clientId: ""                         # OAuth client ID (Jamf Pro 10.48+)
  clientSecret: ""
  accountName: ""                      # Legacy API account (if not using OAuth)
  accountPassword: ""
  computerId: ""                       # Override — auto-detected via serial number
```

### `auth` — Apple Silicon Auth

```yaml
auth:
  localAccount: ""                     # Local admin account name
  localPassword: ""                    # ⚠️ Use keychain instead — see Apple Silicon Setup
```

### `debug` — Testing

```yaml
debug:
  dryRun: false                        # Detect updates but don't install
  testToastIntervalMinutes: 0          # Override toast interval for testing
  testNudgeIntervalMinutes: 0          # Override nudge interval for testing
```

---

## Using \n in Messages

All message fields support `\n` for line breaks and `- ` for bullet points:

```bash
sudo push-cli config set toast.message 'Hello!\n\nmacOS Tahoe is available.\n\n- Enhanced security\n- Better performance\n\nInstallation takes 30-45 minutes.'
```

> **Note:** Use single quotes in zsh to prevent shell interpretation of `!` and `\n`.
