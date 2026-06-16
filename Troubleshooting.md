# Troubleshooting

Common issues, how to diagnose them, and how to read PUSH's logs. If you hit something not covered here, check the log first.

## Reading the logs

PUSH writes two log files:

```
/Library/Management/PUSH/logs/push.log         # Main log — everything PUSH does
/Library/Management/PUSH/logs/push-cli.log     # Daemon stdout/stderr
```

**Quick commands:**
```bash
# Last 50 lines of main log
sudo push-cli log show --tail 50

# Live-tail (follow as new lines arrive)
sudo push-cli log tail

# Search for errors
sudo grep -i "error\|fail" /Library/Management/PUSH/logs/push.log | tail
```

**Log format:**
```
[2026-05-04T17:34:45Z] [DEBUG] [AutoCheck] Starting (dry-run:false force:true)
```

- ISO 8601 UTC timestamp
- Log level: `DEBUG`, `INFO`, `WARN`, `ERROR`
- Component name in brackets
- Message

## Daemon issues

### "LaunchDaemon isn't running"

```bash
# Check if it's loaded
sudo launchctl list | grep com.push
# Should output: <PID>  0  com.push.autoupdate

# If empty, daemon not loaded
sudo launchctl bootstrap system /Library/LaunchDaemons/com.push.autoupdate.plist

# If still failing, check plist syntax
plutil -lint /Library/LaunchDaemons/com.push.autoupdate.plist
```

### "Daemon loaded but not running"

If the daemon shows `0  com.push.autoupdate` (PID is `-` or missing), it's loaded but not actively executing. This is normal between intervals — the daemon runs every hour, then exits.

To verify it's actually firing, check the log timestamps:
```bash
sudo grep "AutoCheck.*Starting" /Library/Management/PUSH/logs/push.log | tail
```

You should see entries roughly an hour apart. If the gaps are much longer, something's wrong.

### "Daemon loaded with PID, but stuck"

If a PID is shown but the daemon hasn't logged anything new in hours:

```bash
# Show its process tree
ps -ef | grep push-cli

# Kill stuck daemon (LaunchDaemon will restart it)
sudo kill -9 <PID>

# Or force a fresh start
sudo launchctl bootout system /Library/LaunchDaemons/com.push.autoupdate.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/com.push.autoupdate.plist
```

## Detection issues

### "PUSH says no updates available, but I know there are"

PUSH detects via `mdmclient` (primary) and `softwareupdate` (fallback). Both can lag behind Apple's actual release.

```bash
# Manual detection check
sudo mdmclient AvailableOSUpdates
sudo softwareupdate --list

# Force PUSH to re-check
sudo push-cli auto-check --force

# Check what PUSH last saw
sudo push-cli log show | grep -i "available updates\|update detected"
```

Common cause: this Mac hasn't been online long enough for Apple's update servers to respond. Wait 1-2 hours and re-check.

### "PUSH detected the wrong version"

Usually a `targetVersion` mismatch.

```bash
# What's PUSH targeting?
sudo push-cli config get update.targetVersion

# What does Apple consider latest?
sudo softwareupdate --list

# Fix:
sudo push-cli config set update.targetVersion "26.4.1"
sudo push-cli auto-check --force
```

## Install issues

### "Install fails with exit 7"

`startosinstall` exit code 7 = authentication failure. Either the saved password is wrong or no Secure Token.

See [Apple-Silicon-Setup#startosinstall-returned-exit-7](Apple-Silicon-Setup#startosinstall-returned-exit-7) for the full diagnosis.

### "Install starts then aborts immediately"

Most likely: preflight check failed mid-install.

```bash
sudo grep "Preflight" /Library/Management/PUSH/logs/push.log | tail -20
```

Look for "Preflight failed" with a reason. Common causes:
- Disk space dropped below threshold during download
- User unplugged from power mid-flow
- Network disconnected

### "Install runs but Mac never reboots"

`startosinstall` should reboot automatically. If it didn't:

```bash
# Check if startosinstall is still running
ps aux | grep startosinstall

# Check its log output
sudo log show --predicate 'subsystem == "com.apple.SoftwareUpdate"' --last 30m
```

Sometimes startosinstall hangs on Apple Silicon. Reboot manually to recover, then re-run `auto-check` post-reboot to determine state.

### "Mac comes back at the same version"

Means startosinstall never actually ran, OR it ran but failed silently.

```bash
# What does PUSH think happened?
sudo push-cli status

# What does state.json say?
sudo cat /Library/Management/PUSH/state.json | python3 -m json.tool

# Look for installStarted: true and installCompleted: false
# That's the "started but never finished" state
```

Reset and retry:
```bash
sudo push-cli reset
sudo push-cli auto-check --force
```

## Wallpaper issues

### "Wallpaper switching not working"

```bash
# Is it enabled?
sudo push-cli config get compliance.wallpaperEnabled

# Is desktoppr installed?
ls -la /usr/local/bin/desktoppr

# Are the wallpaper files there?
ls -la /Library/Management/PUSH/Compliance-Background/

# Test manually
sudo push-cli wallpaper apply non-compliant
```

Common causes:
- `wallpaperEnabled: false`
- desktoppr not installed (run `sudo push-cli wallpaper install-desktoppr`)
- Wallpaper files missing or wrong path
- Running with no console user (wallpaper applies via `launchctl asuser`, needs a logged-in user)

### "Wallpaper applies but reverts immediately"

This happens if some other tool (Jamf wallpaper management, MDM profile, etc.) is competing for control of the desktop.

Check for MDM profiles:
```bash
sudo profiles list | grep -i "wallpaper\|desktop"
```

If found: PUSH's wallpaper change won't stick because MDM re-applies on every login. Choose one or the other.

## Reboot / uptime issues

### "Mac is over the restart threshold, but no prompt appears"

Check the reboot policy state:
```bash
sudo push-cli reboot status
sudo push-cli reboot check
```

If `reboot check` says `quiet`, look at `Next prompt`. The user may have already clicked **Later**, so PUSH is waiting until `uptime.promptIntervalDays` has passed.

For a clean test:
```bash
sudo push-cli reboot reset
sudo push-cli auto-check --force
```

To show the popup immediately without touching the schedule:
```bash
sudo push-cli reboot nudge
```

Manual `reboot nudge` does not restart the Mac after **Restart Now** unless you add `--restart`.

### "`reboot nudge` says Restart not triggered"

That is expected for manual testing:
```bash
sudo push-cli reboot nudge
# User chose Restart Now
# Restart not triggered. Add --restart if you want this command to restart after user approval.
```

Use this only when you want the manual command to restart after approval:
```bash
sudo push-cli reboot nudge --restart
```

The automatic `auto-check` flow does restart when the user chooses **Restart Now**.

## Jamf integration issues

### "EA shows blank in Jamf"

```bash
# Run the EA script manually to see what it returns
sudo bash /Library/Management/PUSH/jamf-eas/ea-os-update-compliance.sh

# (Or wherever you've stored the script — check the EA in Jamf web UI for the actual path)
```

If it returns `<result>...</result>` with content, the script works locally. The issue is then on Jamf's side:
- Check the EA's script body in Jamf web UI matches your file
- Force inventory: `sudo jamf recon`
- Wait 30 seconds, refresh the Mac's inventory in Jamf

### "EA shows old value"

EAs only update on inventory recon. PUSH triggers `jamf recon` after every auto-check, but if recon is failing the EA stays stale.

```bash
# Manual recon
sudo jamf recon

# If recon fails, log will say why
sudo cat /var/log/jamf.log | tail
```

### "Smart Group membership wrong"

Smart Groups update when a Mac's inventory changes. If a Mac SHOULD be in a group but isn't:

1. Check the Mac's actual EA value in Jamf web UI (Mac record → Inventory → Extension Attributes)
2. Compare to the Smart Group's criteria
3. If they should match but don't, force a recon: `sudo jamf recon`

If a Mac is in MULTIPLE groups that should be mutually exclusive (e.g., both "Compliant" and "Past Deadline"), the Smart Group criteria are too loose. Fix the criteria in Jamf web UI:
- "Compliant" should use `is "Compliant"` (exact match), not `like "Compliant"` (substring match — would also match "Non-Compliant")

## Configuration issues

### "Config changes don't take effect"

```bash
# Validate the file
sudo push-cli config validate

# Read what PUSH actually sees
sudo push-cli config show
```

Common causes:
- Edited file but didn't save
- Editor added BOM or wrong encoding (use `vim` or `nano`, not Word/Pages)
- Permissions wrong (`config.yaml` should be `root:wheel` `0644`)

### "config get returns 'Unknown key' for new keys"

If you upgraded from an older PUSH and `config get compliance.wallpaperEnabled` returns "Unknown key", the binary doesn't have that key yet.

```bash
# Check the binary has the new code
sudo strings /Library/Management/PUSH/push-cli | grep "compliance.wallpaperEnabled"

# If empty, upgrade the .pkg
sudo /usr/sbin/installer -pkg PUSH-1.1.0.pkg -target /
```

## State issues

### "Deferral count is wrong"

```bash
# What does state.json say?
sudo cat /Library/Management/PUSH/state.json | python3 -m json.tool | grep deferral

# Reset deferrals only
sudo push-cli reset --deferrals-only
```

### "Deadline is wrong"

```bash
# What's stored?
sudo push-cli config get update.deadline
sudo cat /Library/Management/PUSH/state.json | python3 -m json.tool | grep deadline

# Override manually
sudo push-cli config set update.deadline "2026-05-15T17:00:00Z"

# Or clear and re-detect
sudo push-cli reset --deadline-only
sudo push-cli auto-check --force
```

## Recovery

### "Mac is stuck in some weird state, just reset everything"

```bash
# Nuclear option: reset all runtime state
sudo push-cli reset

# Force a fresh detection cycle
sudo push-cli auto-check --force

# Verify
sudo push-cli status
```

This preserves config (your policies stay intact) but wipes deferrals, deadlines, install state, and last-applied wallpaper. Next auto-check rebuilds everything from current Mac state.

### "Need to completely remove PUSH"

```bash
sudo bash /path/to/PUSH-deployment-fixed/push-uninstall.sh
```

See [Installation#uninstalling](Installation#uninstalling) for options.

## Getting help

If you've worked through this page and the issue persists:

1. **Capture the log:**
   ```bash
   sudo cat /Library/Management/PUSH/logs/push.log > ~/Desktop/push-debug.log
   sudo push-cli config show > ~/Desktop/push-config.txt
   sudo cat /Library/Management/PUSH/state.json > ~/Desktop/push-state.json
   ```

2. **Note the timestamps** of when the problem occurred

3. **Open a GitHub issue** with the log excerpts (REDACT any passwords or PII first)

For quick help on the pilot, contact Sebastian directly via Slack/Teams.
