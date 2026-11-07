# PUSH — Proactive Update Scheduling Helper

Developer: Sebastian Santos · Engine 1.9.1 / Admin 1.1.0 / JamfCheckIn 1.1.0.

PUSH applies a reviewed macOS update policy and keeps users informed. **JamfCheckIn** is the employee menu app. **PUSH Admin** is an IT-only console that builds configured client installers.

**Current test prerelease:** macOS 14+, Apple Silicon and Intel. Ad-hoc signed binaries and unsigned installers; production signing/notarization and a managed pilot remain.

[Download the current test release](https://github.com/sebastiansantos1986/PUSH/releases/tag/v1.9.1-admin-1.1.0) · [Source repository](https://github.com/sebastiansantos1986/PUSH)

## Start here

1. Install **PUSH-Admin-1.1.0.pkg** on your IT Mac.
2. Use **Guided Setup** and review the setup suggestions, support contact and branding.
3. Preview popups with simulated actions.
4. Open **Deployment → Build the complete client installer**. Review paused or live monitoring and choose a new output folder.
5. Deploy profiles through MDM, validate endpoint authorization/dependencies, then deploy the configured installer to an approved pilot.

The generated **PUSH-Configured-Client.pkg** includes PUSH, JamfCheckIn, reviewed YAML and selected images. It excludes PUSH Admin. Its reviewed YAML replaces existing policy after backup. Generic **PUSH-Client-1.9.1.pkg** instead preserves existing YAML and leaves both monitors paused.

Live configured installation defers its first check five minutes. Later policy checks can notify, download/install and restart. Building never installs or activates the result. JamfCheckIn opens at next login or can be opened manually after installation.

## Documentation

- [Installation](Installation) — client versus Admin and configured versus generic packages.
- [PUSH Admin](PUSH-Admin) — drafts, suggestions and previews.
- [Configured Client Builder](Configured-Client-Builder) — all-in-one packaging and installation modes.
- [Deployment Profiles](Deployment-Profiles) — notifications, background items and optional signed restart approval.
- [JamfCheckIn](JamfCheckIn) — employee status and guarded update requests.
- [Deadline Recovery](Deadline-Recovery) — failure reasons, countdowns and bounded retries.
- [Wallpaper and History](Wallpaper-and-History) — image management and saved delivery evidence.
- [Readiness](Readiness), [Configuration](Configuration), [User Experience](User-Experience), [CLI Reference](CLI-Reference).
- [App Updates](App-Updates), [Entra Registration](Entra-Registration), [Apple Silicon Setup](Apple-Silicon-Setup), [Jamf Integration](Jamf-Integration).
- [Testing](Testing), [Troubleshooting](Troubleshooting).

## Verification

**671 offline checks:** 343 engine, 313 Admin/package-builder and 15 JamfCheckIn. Universal builds, signatures and package contents were inspected. Both configured modes were built and inspected without running either installer. No app, profile, live request, monitor, download/install, registration, wallpaper change or restart was executed. Native GUI and actual deployment behavior still need a managed pilot. Older screenshots depict historical layouts.
