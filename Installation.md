# Installation

Current release: **PUSH 1.6.0 + PUSH Admin 0.5.0**. Developer: Sebastian Santos.

## Requirements

- macOS 14 or later; universal binaries contain Apple Silicon and Intel slices.
- Administrator authorization to install the package and apply system configuration.
- Xcode and command-line tools only if building from source.
- Additional managed authorization for unattended OS installation; see [Apple Silicon Setup](Apple-Silicon-Setup).
- Entra production reminders require an enrolled Mac and the supported Jamf registration prerequisites. App installation requires a separately managed Installomator provider.

## Install the current package

Download **PUSH-Readiness-0.5.0.pkg** from the [test release](https://github.com/sebastiansantos1986/PUSH/releases/tag/v1.6.0-readiness). Quit PUSH Admin and allow active PUSH commands to finish, then open the package in Installer. Open **Applications → PUSH Admin → Readiness** yourself afterward.

The release also includes separate engine and Admin installers, a source ZIP, the guide, a verification report, and SHA-256 checksums. The combined package is the recommended download for testing both components together.

This package is unsigned; its binaries are ad-hoc signed. It has not been notarized for fleet deployment. Do not treat the historical deployment scripts as the current test-installation path.

## What installation changes

| Item | Behavior |
| --- | --- |
| CLI and popup app | Updated under `/Library/Management/PUSH` |
| Admin companion | Installed at `/Applications/PUSH Admin.app` |
| Existing configuration/state | Preserved; defaults are used only when no configuration exists |
| Keychain credentials | Preserved |
| Previous files | Backed up under `/Library/Management/PUSH-backups` |
| macOS/app and Entra monitors | Paused; prior definitions are backed up |
| Live actions | Neither app is launched; no upgrade, registration, app update or restart is started |

The package refuses known active installation/download conditions. Let an active workflow finish before retrying installation. Review the installed policy before enabling a monitor, especially any existing expired deadline or automatic-update setting.

## Verify the installed version yourself

```bash
/Library/Management/PUSH/push-cli --version
```

Expected: `push-cli v1.6.0`. PUSH Admin displays version 0.5.0. Then use [Testing](Testing) for simulated popups.

## Build from source

Clone the [repository](https://github.com/sebastiansantos1986/PUSH). Open the top-level **PUSH.xcodeproj**, not the historical nested project copy. The shared scheme is **PUSH-All**.

From the repository root:

```bash
mkdir -p artifacts
xcodebuild -project PUSH.xcodeproj -scheme PUSH-All \
  -configuration Release -derivedDataPath build/Engine \
  CODE_SIGNING_ALLOWED=NO 'ARCHS=arm64 x86_64' ONLY_ACTIVE_ARCH=NO build

bash Packaging/build-local-package.sh \
  "$PWD/build/Engine/Build/Products/Release" \
  "$PWD/artifacts/PUSH-1.6.0-Local-Test.pkg"

bash PUSH-Admin/Packaging/build.sh "$PWD/artifacts"

bash PUSH-Admin/Packaging/build-branding-update.sh \
  "$PWD/artifacts/PUSH-1.6.0-Local-Test.pkg" \
  "$PWD/artifacts/PUSH-Admin-0.5.0.pkg" \
  "$PWD/artifacts/PUSH-Readiness-0.5.0.pkg"
```

These build/package commands do not install the output or launch PUSH. Signing and notarizing a production deployment is separate work.

## Enable monitoring deliberately

Configure and apply the policy through [PUSH Admin](PUSH-Admin), then review Deployment before enabling checks. The first check can run immediately after activation. Both enabled macOS/app policy and enabled Entra policy must be reviewed; activating monitoring is a live action.
