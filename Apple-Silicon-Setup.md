# Apple Silicon Setup

Major macOS upgrades on Apple Silicon Macs require a local administrator account with a **Secure Token** to authenticate `startosinstall`. PUSH handles this automatically using the System Keychain.

---

## Why This Is Required

Apple Silicon Macs use a different security model than Intel. When running `startosinstall` from a daemon (non-interactive session), the password must be explicitly passed via `--user` and `--stdinpass`. Without this, `startosinstall` exits silently without installing anything.

---

## Option 1 — Store in System Keychain (Recommended)

Store the password once using PUSH's auth command. It is encrypted in the System Keychain and never written to disk in plain text.

```bash
sudo push-cli auth set-password --account localadmin
# Enter password when prompted (input is hidden)
```

PUSH will use this automatically at install time — no user prompt needed.

### Verify it's stored:
```bash
push-cli auth show
```

Output:
```
Auth Credentials
────────────────────────────────────────────────
  Account:     localadmin
  Keychain:    ✅ Password stored
```

### Remove credentials:
```bash
sudo push-cli auth clear
```

---

## Option 2 — Via Jamf Post-Install Script

Store the password automatically during Jamf deployment:

```bash
#!/bin/bash
ADMIN_ACCOUNT="localadmin"
ADMIN_PASSWORD="$4"  # Pass as Jamf script parameter

/Library/Management/PUSH/push-cli auth set-password \
  --account "$ADMIN_ACCOUNT" <<< "$ADMIN_PASSWORD"
```

---

## Option 3 — Plain Text in Config (Not Recommended)

You can store the password in config.yaml but this is **not recommended** as it is readable by any root process.

```yaml
auth:
  localAccount: "localadmin"
  localPassword: "your-password-here"
```

PUSH warns you if it detects a plain text password:
```
⚠ Plain text password in config.yaml — migrate: sudo push-cli auth set-password
```

---

## Password Priority

PUSH tries credentials in this order:

1. **System Keychain** — `push-cli auth set-password`
2. **config.yaml** — `auth.localPassword` (plain text fallback)
3. **User prompt** — shows password dialog if nothing stored

---

## Requirements for the Account

The local admin account used must have:
- Local administrator privileges
- A **Secure Token** (required for `startosinstall` on Apple Silicon)
- A **Volume Owner** role (for macOS 11+)

### Check if the account has a Secure Token:
```bash
sysadminctl -secureTokenStatus localadmin
```

### Grant a Secure Token (requires another token-holder):
```bash
sysadminctl -secureTokenOn localadmin -password - -adminUser admin -adminPassword -
```
