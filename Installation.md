# Installation

---

## Prerequisites

- Xcode 15 or later
- [mist-cli 2.2+](https://github.com/ninxsoft/mist-cli/releases) pkg file
- Jamf Pro (for fleet deployment)
- macOS 13+ on target machines

---

## Step 1 — Build from Source

1. Open `PUSH.xcodeproj` in Xcode
2. Select the **push-cli** scheme → **Product → Build** (⌘B)
3. Select the **push-ui** scheme → **Product → Build** (⌘B)
4. Note your DerivedData path (shown in Xcode build log)

---

## Step 2 — Prepare the Deployment Package

Copy your built binaries into the deployment payload:

```bash
export DEBUG="/Users/yourname/Library/Developer/Xcode/DerivedData/PUSH-.../Build/Products/Debug"

cp "$DEBUG/push-cli" PUSH-deployment-fixed/pkg-build/payload/Library/Management/PUSH/push-cli
cp -r "$DEBUG/push-ui.app" PUSH-deployment-fixed/pkg-build/payload/Library/Management/PUSH/push-ui.app
```

Add mist-cli to the payload:
```bash
cp mist-cli.2.2.pkg PUSH-deployment-fixed/pkg-build/payload/Library/Management/PUSH/
```

Your full deployment folder structure should look like this:
```
PUSH-deployment-fixed/
├── build-pkg.sh
├── push-jamf-postinstall.sh
├── push-uninstall.sh
├── README.md
└── pkg-build/
    ├── scripts/
    │   ├── preinstall
    │   └── postinstall
    └── payload/
        └── Library/
            ├── LaunchDaemons/
            │   └── com.push.autoupdate.plist
            └── Management/
                └── PUSH/
                    ├── config.yaml
                    ├── mist-cli.2.2.pkg   ← copy here
                    ├── push-cli           ← copy here
                    └── push-ui.app        ← copy here
```

---

## Step 3 — Build the pkg

```bash
cd PUSH-deployment-fixed
bash build-pkg.sh
```

This creates `PUSH-1.1.0.pkg` which includes:
- push-cli binary
- push-ui.app
- mist-cli installer
- Default config.yaml
- LaunchDaemon plist

---

## Step 4 — Deploy via Jamf

1. Upload `PUSH-1.1.0.pkg` to **Jamf Pro → Packages**
2. Create a **Policy** targeting your Mac fleet
3. Add the package to the policy
4. Add your post-install script (see [[Jamf-Integration]])
5. Set the trigger to **Recurring Check-in** or **Enrollment Complete**
6. Deploy

The postinstall script automatically:
- Installs mist-cli from the bundled pkg
- Loads the LaunchDaemon (runs every hour)
- Creates `/usr/local/bin/push-cli` symlink
- Logs all steps to `/Library/Management/PUSH/logs/push.log`

---

## Manual Install (Testing)

```bash
sudo mkdir -p /Library/Management/PUSH
sudo cp push-cli /Library/Management/PUSH/
sudo cp -r push-ui.app /Library/Management/PUSH/
sudo chmod +x /Library/Management/PUSH/push-cli
sudo /Library/Management/PUSH/push-cli install-daemon --interval 1h
```

---

## Verify Installation

```bash
/Library/Management/PUSH/push-cli --version
# push-cli v1.1.0

/Library/Management/PUSH/push-cli status
# Shows compliance status, schedule, daemon info
```

---

## Uninstall

```bash
sudo bash push-uninstall.sh              # Full removal
sudo bash push-uninstall.sh --keep-logs  # Preserve logs
sudo bash push-uninstall.sh --keep-mist  # Keep mist-cli installed
```

The uninstaller removes:
- LaunchDaemon
- push-cli and push-ui.app
- Keychain credentials
- All /tmp/push-* temp files
- mist-cli (unless --keep-mist)
- pkg receipts
