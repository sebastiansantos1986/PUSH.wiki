# Configured Client Builder

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

Build one employee installer from your reviewed draft in **Deployment → Build the complete client installer**.

## Included

- PUSH engine 1.11.0 and native popups.
- JamfCheckIn 1.1.1 as the only menu app.
- Approved YAML and selected logo/wallpaper images.
- Existing client backup, migration and state-preservation preflights.

PUSH Admin is excluded. The configured package **replaces previous YAML after backup**; the generic client package preserves it instead.

## Installation modes

**Install with monitoring paused** is the default for inspection. No schedule is enabled.

**Start monitoring after installation** requires dry-run off and an enabled macOS or registration policy. The installed jobs use a five-minute interval and `RunAtLoad: false`, deferring first checks. Later live checks can notify, download/install and restart according to policy. Installation verifies the YAML hash before activation. A recorded service load is not upgrade success or authorization.

A bootstrap failure is recorded in `configured-activation.json`; the client can remain installed with monitoring paused/partly loaded. Inspect endpoint Readiness and installer logs. Sleep/session conditions can delay scheduled execution.

## Output folder

| File | Purpose |
| --- | --- |
| PUSH-Configured-Client.pkg | The one installer to deploy. |
| Profiles/ | MDM-delivered computer profiles. |
| PolicyPayload/ | Reviewed YAML/images for inspection; already included in the installer. |
| manifest.json | Mode, policy/source-client hashes and file-integrity manifest. |
| READ-ME-FIRST.txt | Package-specific deployment instructions. |

Existing output folders are not replaced. The build snapshots the reviewed policy; subsequent draft edits do not change a build in progress. No separate policy package or activation script is needed for this path.

## Limits and prerequisites

MDM profiles, enrollment and managed update authorization remain separate requirements. Mist, a protected Installomator provider and registration products are external prerequisites where selected; setup suggestions identify them. A local file on the admin Mac is not fleet verification.

Current embedded local binaries are ad-hoc signed; generated packages are unsigned. Verify Developer ID signing/notarization before fleet rollout. Uptime gentle restart cannot be packaged with a mismatched production approval: the embedded signed executable must match the selected identity and hash.

Building runs only packaging tools. It never runs an installer, PUSH or launchctl on the build Mac. The activation scripts are created for future installation, not executed during the build.

## Popup experience release

See [Popup Experience](Popup-Experience) for customizable major-demo/notice windows, personalized banners, standalone notices, Apple hardware checks and the isolated major-only package. Optional upgrades remain simulation-only. Existing required-update windows retain their layouts.
