# CLI Reference

Every `push-cli` command, what it does, and when to use it. Run `push-cli --help` for the in-binary version of this list.

All install/auth/wallpaper commands require `sudo`. Read-only commands (`status`, `check`, `log show`) can run as the user.

## Detection & compliance

### `auto-check`
Runs the full nudge schedule + Jamf EA report. This is what the LaunchDaemon calls every hour.

```bash
sudo push-cli auto-check          # Normal run, respects alert window
sudo push-cli auto-check --force  # Run regardless of alert window or weekday checks
sudo push-cli auto-check --dry-run # Show what would happen, change nothing
```

When `--force` is useful: testing config changes immediately, manual recon after fixing a stuck Mac.

### `check`
Silent compliance check. No output, exit code only.

```bash
sudo push-cli check; echo $?
# 0 = compliant
# 1 = non-compliant
# 2 = error reading state
```

Designed for use in scripts and Jamf EA fallback paths.

### `status`
Human-readable compliance overview. Run anytime to see current state.

```bash
sudo push-cli status

# Output:
# Compliance:           Non-Compliant
# Current macOS:        15.7.4
# Target version:       26.4.1
# Deadline:             2026-05-11T15:27:59Z (3 days)
# Deferrals used:       1/7
# Last auto-check:      2026-05-04T17:34:45Z
# LaunchDaemon:         Loaded (running every 1h)
# Wallpaper:            Enabled, last applied: non-compliant
```

## Install

### `install`
Begin the install workflow. Equivalent to the user clicking "Begin Upgrade" in the soft nudge.

```bash
sudo push-cli install                  # Use saved password from keychain
sudo push-cli install --user-prompt    # Force prompt for password (ignore saved)
```

Sequence: preflight checks → download (if needed) → run startosinstall → reboot.

### `download`
Download installer only — don't begin install. Useful for staging downloads ahead of a deadline.

```bash
sudo push-cli download
```

Downloads land in `/Library/Management/PUSH/InstallerCache/` and persist across reboots.

### `install-extras`
Run all non-OS updates in the background (Safari, XProtect, MRT, etc.). Skipped automatically by `auto-check` if `auto.autoInstallExtras: true`.

```bash
sudo push-cli install-extras
```

### `install-safari`
Install Safari update specifically (subset of `install-extras`).

```bash
sudo push-cli install-safari
```

## Authentication (Apple Silicon)

Apple Silicon requires Secure-Token credentials to run `startosinstall`. PUSH supports two paths:

**Path 1 — Admin-set password** (legacy approach):
```bash
sudo push-cli auth set-password --account localadmin
# Enter password when prompted (input hidden)
```

**Path 2 — End-user password capture** (default in v1.1):
The user's password is captured during soft-nudge engagement. No admin command needed.

### `auth show`
Show admin credential status.
```bash
sudo push-cli auth show
# Output:
# Admin account:       localadmin
# Stored:              Yes
# Last verified:       2026-05-01T10:23:11Z
# Secure Token:        Yes
```

### `auth show-user-password`
Show end-user password capture status.
```bash
sudo push-cli auth show-user-password
# Output:
# Captured:            Yes
# Account:             sebastian.santos
# Stored:              2026-05-04T22:15:30Z
# Secure Token:        Yes
```

### `auth clear`
Remove all stored credentials.
```bash
sudo push-cli auth clear              # Clear admin
sudo push-cli auth clear --user       # Clear user-saved password
sudo push-cli auth clear --all        # Clear both
```

### `auth set-password`
Manually store admin password.
```bash
sudo push-cli auth set-password --account localadmin
# Enter password (hidden input)

# Or pipe non-interactively (be careful with shell history)
sudo push-cli auth set-password --account localadmin <<< "your-password"
```

## Wallpaper (compliance signaling)

### `wallpaper enable` / `wallpaper disable`
Convenience verbs that toggle `compliance.wallpaperEnabled`.

```bash
sudo push-cli wallpaper enable
sudo push-cli wallpaper disable
```

### `wallpaper apply`
Force-apply a specific wallpaper state. Ignores `wallpaperEnabled` setting.

```bash
sudo push-cli wallpaper apply compliant
sudo push-cli wallpaper apply non-compliant
sudo push-cli wallpaper apply auto       # Decide based on current vs target
```

### `wallpaper status`
Show wallpaper config and last-applied state.

```bash
sudo push-cli wallpaper status

# Output:
# 🖼  Compliance Wallpaper
# ──────────────────────────────────────────────────
#   Enabled:                 Yes
#   Last applied state:      non-compliant
#   Compliant image:         /Library/Management/PUSH/Compliance-Background/compliant.jpg
#     Exists:                ✅
#   Non-compliant image:     /Library/Management/PUSH/Compliance-Background/non-compliant.jpg
#     Exists:                ✅
#   desktoppr binary:        /usr/local/bin/desktoppr
#     Installed:             ✅
#   desktoppr installer:     /Library/Management/PUSH/Compliance-Background/desktoppr.pkg
#     Bundled:               ✅
#   Background color:        #020C19
#   Scale mode:              fit
```

### `wallpaper install-desktoppr`
Force lazy-install of desktoppr from bundled .pkg.

```bash
sudo push-cli wallpaper install-desktoppr
```

Normally fires automatically when `wallpaper apply` is first called and desktoppr isn't installed.

## LaunchDaemon

### `install-daemon`
Install the LaunchDaemon. The .pkg installer does this automatically — only run manually if it's missing.

```bash
sudo push-cli install-daemon                     # Default: every 1 hour
sudo push-cli install-daemon --interval 2h       # Custom interval
# Valid intervals: 1h, 2h, 4h, 8h, 12h, 24h
```

### `uninstall-daemon`
Remove and unload the LaunchDaemon.

```bash
sudo push-cli uninstall-daemon
```

## Configuration

### `config show`
Print the entire config.yaml.
```bash
sudo push-cli config show
```

### `config get <key>`
Read a single key.
```bash
sudo push-cli config get update.targetVersion
sudo push-cli config get compliance.wallpaperEnabled
sudo push-cli config get uptime.enabled
```

Keys use dot notation. Top-level sections: `update`, `auto`, `ui`, `toast`, `schedule`, `preflight`, `jamf`, `compliance`, `uptime`.

### `config set <key> <value>`
Write a single key. Preserves comments and YAML formatting.
```bash
sudo push-cli config set update.targetVersion "26.4.1"
sudo push-cli config set jamf.reportEAAfterCheck false
sudo push-cli config set toast.position "bottomRight"
```

### `config validate`
Parse the file and report syntax errors.
```bash
sudo push-cli config validate
# Output: ✓ Config is valid
# Or:     ✗ Line 47: invalid YAML — unexpected character ':'
```

## Popups (testing UI without waiting)

Useful for verifying UI changes without waiting for real triggers.

```bash
sudo push-cli popup softNudge
sudo push-cli popup hardBlock
sudo push-cli popup toast
sudo push-cli popup downloading --download-progress 0.5
sudo push-cli popup installing
sudo push-cli popup preflightDisk --disk-available 8 --disk-required 40
sudo push-cli popup error --error "Something went wrong"
sudo push-cli popup uptimeWarning
sudo push-cli popup uptimeForce
sudo push-cli popup passwordCapture
sudo push-cli popup datePicker
```

All of these dismiss without affecting state — pure UI dry-runs.

## Maintenance

### `reset`
Clear runtime state. Useful when testing.
```bash
sudo push-cli reset                       # Reset everything
sudo push-cli reset --deferrals-only      # Reset just the deferral counter
sudo push-cli reset --deadline-only       # Clear deadline (will recalculate next check)
```

### `log show`
Print the main log.
```bash
push-cli log show
push-cli log show --tail 100              # Last 100 lines only
```

### `log tail`
Live-tail the log.
```bash
push-cli log tail                          # Follow main log
push-cli log tail --daemon                 # Follow LaunchDaemon stdout
```

### `log clear`
Truncate the log file (keeps it open for the daemon).
```bash
sudo push-cli log clear
```

### `report`
Generate an HTML compliance report. Output lands in `/tmp/push-report.html`.
```bash
sudo push-cli report
```

### `self-update`
Check for and apply PUSH updates (placeholder — currently checks GitHub releases).
```bash
sudo push-cli self-update
```

### `--version`
```bash
push-cli --version
# Output: PUSH 1.1.0 (build 5a9980c, May 2026)
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success / compliant |
| 1 | Non-compliant (for `check`) / generic error |
| 2 | Configuration error |
| 3 | Permissions error (need sudo) |
| 4 | Preflight failure (disk, battery, network) |
| 5 | Auth/credential failure |
| 6 | Install command failed (mist-cli or startosinstall) |
| 7 | startosinstall returned exit 7 (auth/secure-token issue) |
| 8 | User cancelled |

These are stable across PUSH versions — scripts can rely on them.
