# Troubleshooting

---

## Reading Logs

```bash
# Main log (all events)
push-cli log show
push-cli log tail          # Live follow

# Daemon stdout (LaunchDaemon output)
tail -f /Library/Management/PUSH/logs/push-cli.log

# UI log
cat /tmp/push-ui.log
```

---

## Common Issues

### Toast / Nudge not appearing

**Check the alert window:**
```bash
push-cli status | grep "Alert window"
# Should be: 8:00–18:00 (weekdays only)
```

PUSH only shows UI during the configured alert window. Override for testing:
```bash
sudo push-cli config set alertStartHour 0
sudo push-cli config set alertEndHour 24
```

**Check the daemon is running:**
```bash
sudo launchctl print system/com.push.autoupdate | grep "state\|last exit"
# state = running ✅
# last exit code = (never exited) ✅
```

If you see `last exit code = 78: EX_CONFIG`, the daemon binary path is wrong:
```bash
sudo sed -i '' 's|/usr/local/bin/push-cli|/Library/Management/PUSH/push-cli|g' \
    /Library/LaunchDaemons/com.push.autoupdate.plist
sudo launchctl bootout system /Library/LaunchDaemons/com.push.autoupdate.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.push.autoupdate.plist
```

**Check next toast/nudge time:**
```bash
push-cli status | grep "Next"
# Next toast: in 45 minutes
# Next nudge: in 22 hours
```

Force a run immediately:
```bash
sudo push-cli auto-check --force
```

---

### Download stuck at 0% or 1%

mist-cli buffers its output — the progress bar will appear static until it starts writing to disk. Check if it's actually running:

```bash
ps aux | grep mist
du -sh /private/tmp/com.ninxsoft.mist/ 2>/dev/null
```

If nothing is in the mist temp directory and softwareupdate isn't running, the download may have stalled. Kill and retry:
```bash
sudo pkill -x push-cli
sudo pkill mist
sudo push-cli auto-check --force
```

---

### startosinstall fails — "not enough free space"

PUSH checks disk space before running startosinstall, but the error can still occur if space was consumed between the check and install.

**Check available space:**
```bash
df -h /
```

Minimum required: **40 GB free** (18 GB for the upgrade + overhead).

Free up space:
- Empty Trash
- Remove old iOS backups: **Finder → Locations → your Mac → Manage**
- Clear Downloads folder
- Move files to iCloud

---

### Password prompt keeps appearing (Apple Silicon)

The local admin password is not stored in the keychain, or the stored password is wrong.

**Check credential status:**
```bash
push-cli auth show
```

**Re-store the password:**
```bash
sudo push-cli auth clear
sudo push-cli auth set-password --account localadmin
```

**Verify the account has a Secure Token:**
```bash
sysadminctl -secureTokenStatus localadmin
```

---

### "Outside alert window" in logs

```
[AutoCheck] Outside alert window — skipping nudge
```

This is normal — PUSH is respecting the schedule. If you want to test outside hours:
```bash
sudo push-cli config set alertStartHour 0
sudo push-cli config set alertEndHour 24
sudo push-cli auto-check --force
```

Remember to reset after testing:
```bash
sudo push-cli config set alertStartHour 8
sudo push-cli config set alertEndHour 18
```

---

### Nudge firing every run instead of once per day

This was a known issue with concurrent daemon runs when `nextNudgeDate` wasn't saved before the popup opened. Fixed in v1.1.0.

If still occurring, reset state:
```bash
sudo push-cli reset --deferrals-only
sudo push-cli auto-check --force
```

---

### mist-cli not installing during postinstall

The postinstall script uses a glob (`mist-cli*.pkg`) to find the installer regardless of version number in the filename. If mist-cli isn't being installed:

```bash
# Check if the pkg is in the payload
ls /Library/Management/PUSH/mist-cli*.pkg

# Check postinstall log
grep "mist" /Library/Management/PUSH/logs/push.log
```

---

## Useful Diagnostic Commands

```bash
# Full status
push-cli status

# Check current macOS version
sw_vers -productVersion

# Check if mist-cli is installed
mist --version

# Check LaunchDaemon
sudo launchctl print system/com.push.autoupdate

# Check keychain
push-cli auth show

# Validate config
push-cli config validate

# Test all popups
sudo push-cli popup softNudge
sudo push-cli popup toast
sudo push-cli popup error --error "Test error"

# Reset for clean test
sudo push-cli reset --deferrals-only
sudo push-cli auto-check --force
```

---

## Log Entries Explained

| Log Entry | Meaning |
|-----------|---------|
| `[AutoCheck] Starting` | Daemon fired, beginning update check |
| `[AutoCheck] Outside alert window` | Normal — outside 8am-6pm window |
| `[AutoCheck] Daily nudge due` | 24 hours since last nudge |
| `[AutoCheck] Hourly toast due` | 1 hour since last toast |
| `[AutoCheck] Nothing due` | Schedule check passed, nothing to show |
| `[Install] caffeinate started` | Sleep prevention active |
| `[Install] Major upgrade — using mist-cli` | mist-cli selected as download method |
| `[Install] mist-cli failed` | Falling back to softwareupdate |
| `[Install] Validating installer` | Gatekeeper check before startosinstall |
| `[Install] Running startosinstall` | Machine will reboot soon |
| `[AutoCheck] Already compliant` | Machine on required version |
| `[AutoCheck] Post-upgrade first run` | First run after successful upgrade |
| `[Jamf] EA reported` | Extension Attribute updated in Jamf |
