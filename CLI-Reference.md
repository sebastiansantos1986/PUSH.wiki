# CLI Reference

All commands use the full binary path `/Library/Management/PUSH/push-cli` or the symlink `push-cli` (available after installation).

Commands that modify state or system files require `sudo`.

---

## Detection & Compliance

### `auto-check`
Detect available updates and run the nudge schedule.

```bash
sudo push-cli auto-check              # Normal run (respects alert window)
sudo push-cli auto-check --force      # Force run regardless of schedule
sudo push-cli auto-check --dry-run    # Detect only, don't write config
```

### `status`
Show full compliance status including version, deferrals, schedule, daemon, and auth.

```bash
push-cli status
```

Output includes:
- Current vs target macOS version
- Deferral count and next nudge/toast times
- Daemon interval and running state
- Keychain credential status

### `check`
Silent compliance check — useful for Jamf EA scripts.

```bash
push-cli check
# Exits 0 = compliant, 1 = non-compliant
```

---

## Install

### `install`
Start the full install workflow interactively.

```bash
sudo push-cli install
```

### `download`
Download the installer without installing.

```bash
sudo push-cli download                     # Auto method
sudo push-cli download --method mist       # Force mist-cli
sudo push-cli download --method native     # Force softwareupdate
sudo push-cli download --beta              # Include beta builds
```

### `install-extras`
Install non-system updates (Safari, firmware, etc.).

```bash
sudo push-cli install-extras
```

---

## Auth (Apple Silicon)

### `auth set-password`
Store local admin password in the System Keychain.

```bash
sudo push-cli auth set-password
sudo push-cli auth set-password --account localadmin
```

### `auth show`
Show credential status.

```bash
push-cli auth show
```

### `auth clear`
Remove stored credentials from keychain.

```bash
sudo push-cli auth clear
```

---

## Daemon

### `install-daemon`
Install the LaunchDaemon that runs `auto-check` on a schedule.

```bash
sudo push-cli install-daemon                  # Default: every 1 hour
sudo push-cli install-daemon --interval 2h    # Every 2 hours
sudo push-cli install-daemon --interval 30m   # Every 30 minutes (testing)
```

Valid intervals: `1m, 5m, 30m, 1h, 2h, 4h, 8h, 12h, 24h`

### `uninstall-daemon`
Remove the LaunchDaemon.

```bash
sudo push-cli uninstall-daemon
```

---

## Config

### `config show`
Show the full config file.

```bash
push-cli config show
```

### `config get`
Get a specific config value.

```bash
push-cli config get schedule.alertStartHour
push-cli config get update.maxDeferrals
```

### `config set`
Set a config value.

```bash
sudo push-cli config set schedule.alertStartHour 9
sudo push-cli config set toast.position "bottomRight"
sudo push-cli config set preflight.minDiskSpaceGB 50
sudo push-cli config set toast.message 'Your message here'
```

### `config validate`
Validate the config file for errors.

```bash
push-cli config validate
```

---

## Popups (Testing)

Manually trigger any popup state for testing or screenshots.

```bash
sudo push-cli popup softNudge
sudo push-cli popup hardBlock
sudo push-cli popup toast
sudo push-cli popup passwordPrompt
sudo push-cli popup downloading --download-progress 0.42 --download-subtitle "Downloading macOS… 42%"
sudo push-cli popup installing
sudo push-cli popup rebooting
sudo push-cli popup compliant
sudo push-cli popup error --error "Something went wrong"
sudo push-cli popup preflightDisk --disk-available 8.5 --disk-required 40
sudo push-cli popup preflightPower
```

---

## Maintenance

### `reset`
Reset state — useful for testing.

```bash
sudo push-cli reset                   # Reset everything
sudo push-cli reset --deferrals-only  # Reset deferral count only
```

### `log`

```bash
push-cli log show      # Show full log
push-cli log tail      # Live tail
push-cli log clear     # Clear log
```

### `report`
Generate a compliance report.

```bash
push-cli report          # Human-readable
push-cli report --json   # JSON format
push-cli report --csv    # CSV format
```

### `self-update`
Check for and apply PUSH updates.

```bash
push-cli self-update --check    # Check only (exit 1 = update available)
sudo push-cli self-update       # Download and apply update
```

### `--version`
```bash
push-cli --version
# push-cli v1.1.0
```
