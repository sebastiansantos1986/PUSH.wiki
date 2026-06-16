# Installation

PUSH ships as a single .pkg that installs both binaries (`push-cli` and `push-ui.app`), the LaunchDaemon, bundled helper installers, and optional compliance wallpaper assets. All you do on the target Mac is run the installer.

## TL;DR

```bash
sudo /usr/sbin/installer -pkg PUSH-1.1.0.pkg -target /
```

That's it. Postinstall hooks set up the LaunchDaemon, create the symlink at `/usr/local/bin/push-cli`, install bundled `mist-cli` if present, and leave `desktoppr` ready for lazy install when wallpaper switching is enabled.

## Building the .pkg

```bash
# 1. Open the project in Xcode
open PUSH.xcodeproj

# 2. Build both targets
#    - Select push-cli scheme, build (⌘B)
#    - Select push-ui scheme, build (⌘B)
#    Output lands in DerivedData

# 3. Build the .pkg
cd PUSH-deployment-fixed
./build-pkg.sh
```

The build-pkg.sh script:
- Finds the latest Debug build in DerivedData
- Copies push-cli and push-ui.app into the payload
- Bundles `mist-cli.pkg` if present in the payload
- Bundles `desktoppr.pkg` if present in `Compliance-Background/`
- Bundles compliance wallpaper images from `Compliance-Background/`
- Generates `PUSH-1.1.0.pkg` (~3.9MB unsigned)

For production, sign and notarize with `--sign "Developer ID Installer: Your Org"`.

Before building a production package, confirm these files exist in the payload:
```bash
ls -la pkg-build/payload/Library/Management/PUSH/mist-cli.pkg
ls -la pkg-build/payload/Library/Management/PUSH/Compliance-Background/desktoppr.pkg
ls -la pkg-build/payload/Library/Management/PUSH/Compliance-Background/compliant.jpg
ls -la pkg-build/payload/Library/Management/PUSH/Compliance-Background/non-compliant.jpg
```

## Deployment paths

### Path 1 — Manual install (dev/testing)

```bash
# On the target Mac
sudo /usr/sbin/installer -pkg PUSH-1.1.0.pkg -target /

# Verify
sudo /Library/Management/PUSH/push-cli status
```

### Path 2 — Jamf policy (production)

1. **Upload the .pkg to Jamf**
   - Settings → Computer Management → Packages → New
   - Upload `PUSH-1.1.0.pkg`

2. **Create a policy**
   - Computers → Policies → New
   - General: name, trigger (typically Recurring Check-in or a custom trigger), frequency
   - Packages: add `PUSH-1.1.0.pkg`
   - Scope: target Smart Group or test users
   - Save and enable

3. **Optional: post-install configuration**
   - Add a Script payload that runs after the package installs
   - Use this to set per-environment config like `update.targetVersion`, `jamf.url`, `jamf.eaName`

   Example post-install script:
   ```bash
   #!/bin/bash
   /Library/Management/PUSH/push-cli config set update.targetVersion "26.4.1"
   /Library/Management/PUSH/push-cli config set jamf.url "https://yourtenant.jamfcloud.com"
   /Library/Management/PUSH/push-cli config set jamf.eaName "PUSH — OS Update Compliance EA"
   ```

## What the installer does

The .pkg's postinstall script:

1. Creates `/Library/Management/PUSH/` if missing
2. Copies binaries:
   - `/Library/Management/PUSH/push-cli` (root daemon)
   - `/Library/Management/PUSH/push-ui.app` (user-facing UI)
3. Copies the bundled `config.yaml` (only if not already present — never overwrites your edits)
4. Creates symlink `/usr/local/bin/push-cli → /Library/Management/PUSH/push-cli`
5. Loads the LaunchDaemon at `/Library/LaunchDaemons/com.push.autoupdate.plist`
6. Creates `/Library/Management/PUSH/Compliance-Background/` and copies wallpaper assets
7. Installs bundled `mist-cli.pkg` if present
8. Runs `push-cli auto-check` immediately so first inventory is fast

## File layout after install

```
/Library/Management/PUSH/
├── push-cli                          # Daemon binary
├── push-ui.app/                      # UI popup app
├── config.yaml                       # Policy config (operator-edited)
├── mist-cli.pkg                      # Installed by postinstall if bundled
├── state.json                        # Runtime state (created on first run)
├── logs/
│   ├── push.log                      # Main log
│   └── push-cli.log                  # Daemon stdout
└── Compliance-Background/
    ├── compliant.jpg
    ├── non-compliant.jpg
    └── desktoppr.pkg                 # Lazy-installed if wallpaperEnabled: true
/Library/LaunchDaemons/
└── com.push.autoupdate.plist         # LaunchDaemon, runs every hour
/usr/local/bin/
└── push-cli → /Library/Management/PUSH/push-cli  # Symlink
```

## Verifying a fresh install

```bash
# Confirm binaries are in place
ls -la /Library/Management/PUSH/push-cli /Library/Management/PUSH/push-ui.app

# Confirm LaunchDaemon is loaded
sudo launchctl list | grep com.push

# Confirm symlink works
which push-cli         # → /usr/local/bin/push-cli
push-cli --version

# Run an auto-check manually
sudo push-cli auto-check --force

# Confirm bundled helpers/assets are present
ls -la /Library/Management/PUSH/mist-cli.pkg
ls -la /Library/Management/PUSH/Compliance-Background/

# Confirm reboot policy commands work
sudo push-cli reboot status
sudo push-cli reboot check
```

## Updating PUSH

Re-running the installer with a newer .pkg performs an in-place upgrade:
```bash
sudo /usr/sbin/installer -pkg PUSH-1.2.0.pkg -target /
```

The postinstall preserves your `config.yaml` and `state.json`. Only binaries and bundled assets are replaced.

## Uninstalling

The deployment folder includes `push-uninstall.sh`:

```bash
sudo bash PUSH-deployment-fixed/push-uninstall.sh              # Full removal
sudo bash PUSH-deployment-fixed/push-uninstall.sh --keep-logs  # Preserve logs
sudo bash PUSH-deployment-fixed/push-uninstall.sh --keep-mist  # Preserve mist-cli install
```

This:
- Unloads and removes the LaunchDaemon
- Deletes `/Library/Management/PUSH/`
- Removes the symlink at `/usr/local/bin/push-cli`
- Optionally removes mist-cli (`/usr/local/bin/mist`)

## Troubleshooting install failures

**"Package is not signed" warning on macOS 13+:**
- Sign the .pkg with a Developer ID Installer cert before deploying via Jamf
- For dev/testing only: right-click .pkg → Open → confirm dialog

**Postinstall fails silently:**
- Check `/var/log/install.log` for errors during install
- Re-run the .pkg with verbose flag: `sudo installer -pkg PUSH-1.1.0.pkg -target / -verbose`

**LaunchDaemon won't load:**
- Verify plist permissions: `ls -la /Library/LaunchDaemons/com.push.autoupdate.plist` should show `-rw-r--r-- root:wheel`
- Check launchctl errors: `sudo launchctl bootstrap system /Library/LaunchDaemons/com.push.autoupdate.plist`

See [Troubleshooting](Troubleshooting) for runtime issues.
