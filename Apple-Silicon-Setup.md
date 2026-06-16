# Apple Silicon Setup

Apple Silicon Macs (M1/M2/M3/M4) require user credentials with a Secure Token to run `startosinstall`. This is an Apple security requirement, not a PUSH limitation. This page covers how PUSH handles credentials and what you need to set up.

## The Secure Token problem

On Apple Silicon, only accounts with a Secure Token can authorize OS upgrades. macOS asks for the password of such an account when running `startosinstall`. PUSH automates this by capturing the password ahead of time and storing it in Keychain.

**A Secure Token is granted to:**
- The first user account created on the Mac (typically the user)
- Any account that's logged in when FileVault is enabled
- Accounts manually granted via `sysadminctl -secureTokenOn`

**A Secure Token is NOT automatically granted to:**
- New admin accounts created post-setup
- Accounts created via MDM (Jamf, etc.) without explicit token grant

This is why the "create a local admin via Jamf" approach typically doesn't work — the Jamf admin account exists but has no Secure Token.

## PUSH's two credential paths

### Path 1 — End-user password capture (default in v1.1)

The user's existing account already has a Secure Token (assuming standard setup). PUSH captures their password during normal soft-nudge engagement.

**How it works:**
1. User sees the soft nudge popup
2. User clicks ANY button (Begin Upgrade / Schedule / Later)
3. If no password is saved yet, a password capture dialog appears
4. User enters their Mac password (the same one used to log in)
5. PUSH validates it locally and stores it in the user's login Keychain
6. Future nudges don't re-prompt

**Verifying it worked:**
```bash
sudo push-cli auth show-user-password
# Output:
# Console user:        sebastian.santos
# Status:              Saved and valid
```

### Path 2 — Admin-set password (legacy)

If you have a centralized admin account with a Secure Token (rare, but possible if you've been managing this yourself), PUSH can use that instead.

**How it works:**
1. IT admin runs the command on each Mac (or via Jamf script)
2. Password stored in System Keychain
3. PUSH uses the admin password for all installs — never prompts the user

**Setup:**
```bash
sudo push-cli auth set-password --account YOUR_ADMIN_USERNAME
# Enter password when prompted (input is hidden)
```

Or via Jamf script (be careful with secrets in scripts):
```bash
#!/bin/bash
ADMIN_PASS="$1"  # Pass via Jamf parameter, NEVER hardcode
sudo /Library/Management/PUSH/push-cli auth set-password --account localadmin <<< "$ADMIN_PASS"
```

**Verifying:**
```bash
sudo push-cli auth show
# Admin account:       localadmin
# Stored:              Yes
# Secure Token:        Yes
```

## Which path to use

| Scenario | Recommended path |
|---|---|
| Pilot with personal Macs, users know their password | Path 1 (end-user capture) |
| Self-managed users without sweeping admin coverage | Path 1 |
| You've already deployed a Secure-Token admin to all Macs | Path 2 |
| Mixed fleet with some admin coverage | Both — Path 2 fills in where Path 1 hasn't captured yet |

**Honest take for v1.1 pilot:** Path 1 is what we're using. It avoids the LAPS / centralized-admin complexity, which we explored and parked because CasperLocalAdmin doesn't have Secure Token across our fleet.

## How PUSH chooses at install time

When `push-cli install` runs, it tries credentials in this order:

1. **Saved user password** (Path 1) — if `auth show-user-password` reports "Saved and valid"
2. **Saved admin password** (Path 2) — if `auth show` reports "Stored: Yes"
3. **Interactive prompt** (last resort) — modal asks user to enter password right now

If all three fail, install errors out. The user is shown an error popup, and IT can investigate.

## Verifying Secure Token status

Check whether ANY local account has a Secure Token (so you know which path to use):

```bash
# List all accounts with Secure Tokens
sudo dscl . list /Users | while read user; do
    if /usr/bin/dscl . read /Users/"$user" AuthenticationAuthority 2>/dev/null | grep -q SecureToken; then
        echo "$user has Secure Token"
    fi
done
```

## Troubleshooting

### "startosinstall returned exit 7"

Exit code 7 from startosinstall = authentication failure. The credentials provided don't have a Secure Token, OR the password is wrong.

**Diagnose:**
```bash
sudo push-cli auth show
sudo push-cli auth show-user-password

# If both say no usable credentials exist — no credentials yet. User hasn't engaged with a soft nudge.
# If saved password is wrong — most common cause. User changed their Mac password but didn't update PUSH.
```

**Fix:**
- Path 1: prompt user to re-engage soft nudge, will re-capture
- Path 2: re-run `sudo push-cli auth set-password`

### Saved password is no longer valid

If the user changes their Mac password, the saved Keychain item may no longer validate.

**Fix:** show the password prompt again so PUSH can validate and save the new password:
```bash
sudo push-cli popup passwordPrompt
sudo push-cli auth show-user-password
```

### "User not in passwd database"

Means the configured admin account doesn't exist on this Mac.

**Fix:**
- Use `dscl . list /Users` to see what accounts exist
- Set `auth set-password` with the actual username

### FileVault prompt at install time

If PUSH's saved password isn't accepted, the `startosinstall` falls through to FileVault's interactive prompt. This is unexpected for forced installs and means credentials are broken.

**Fix:** clear and re-set credentials, then test in dry-run mode.

## Security considerations

**Where the password is stored:**
- User login Keychain
- Encrypted at rest with the Mac's hardware key
- Validated before being saved

**What PUSH does NOT do:**
- Store the password in plaintext anywhere on disk
- Send the password over the network (it's only used locally to feed startosinstall)
- Write the password to logs (passwords are redacted in all log output)
- Write the password to `/tmp` or any handoff file

**Auditing access:**
```bash
# Show what's in the keychain entry (without exposing the password itself)
sudo push-cli auth show-user-password
# Output shows metadata but NOT the password
```

The password can be used by privileged local code on the Mac. That's a fundamental property of storing credentials for unattended OS installs. PUSH keeps it out of config files, temp files, shell command strings, and logs.

## When you can skip credentials entirely

**Minor updates** (e.g., 15.7.4 → 15.7.5) typically don't need user credentials. They run via `softwareupdate` which handles auth differently. PUSH's credential storage is primarily for major upgrades (e.g., 15 → 26).

If your fleet only ever does minor updates and never majors, you might never hit the credential capture flow. But it's harmless to have it ready.
