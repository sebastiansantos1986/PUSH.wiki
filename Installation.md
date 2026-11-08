# Installation

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

[Download release assets](https://github.com/sebastiansantos1986/PUSH/releases/tag/v1.11.0-admin-1.3.0).

| Installer | Use |
| --- | --- |
| PUSH-Admin-1.3.0.pkg | IT workstations only; does not activate PUSH. |
| PUSH-Client-1.11.0.pkg | Generic client: PUSH + JamfCheckIn, preserves existing YAML, pauses both monitors. Fresh policy disables automation and enables dry-run. |
| PUSH-Configured-Client.pkg | Built by Admin: reviewed YAML/images included; replaces previous policy after backup; explicit paused/live installation mode. |

Employee clients do not receive Admin or a second menu app. The old PUSH Status menu is retired after backup. An Admin app from an older combined package is not silently deleted: remove it through your management workflow on employee Macs after review.

## Configured deployment

Follow [Configured Client Builder](Configured-Client-Builder). Pause existing monitoring before changing profiles/policy. Deploy MDM profiles and required endpoint prerequisites, then install the reviewed client on a pilot. A package cannot enroll a Mac or provision a bootstrap token.

Paused mode leaves monitoring off. Live mode requires dry-run off and an enabled macOS or registration workflow, loads selected schedules, and delays first checks five minutes. Subsequent live checks can update/restart according to policy. Activation status is saved in `/Library/Management/PUSH/configured-activation.json`; inspect Readiness and installer logs if a service did not load.

Previous PUSH and JamfCheckIn files are backed up; existing state/credentials/runtime data are preserved. Unsafe policy/image symlinks stop replacement. JamfCheckIn starts at the next graphical login or can be opened after installation.

## Build from source

Use the top-level `PUSH.xcodeproj`; `JamfCheckIn/JamfCheckIn.xcodeproj` builds the employee menu app.

```bash
bash Packaging/build-test-release.sh "$PWD/artifacts"
```

Choose a new output directory. This builds generic engine, client and Admin packages without installing them. Admin contains the matching generic client as a resource for export/build, not as an automatically installed component.

Local binaries are ad-hoc signed and installers unsigned. Developer ID signing/notarization and a managed pilot remain before production rollout. See the repository guides for signature/profile scope.

## Popup experience release

See [Popup Experience](Popup-Experience) for customizable major-demo/notice windows, personalized banners, standalone notices, Apple hardware checks and the isolated major-only package. Optional upgrades remain simulation-only. Existing required-update windows retain their layouts.
