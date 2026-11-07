# PUSH — Proactive Update Scheduling Helper

**Developer: Sebastian Santos** · MIT license · Attribution ID: `PUSH-DEV-SEBASTIAN-SANTOS`

PUSH helps administrators discover macOS updates, remind users, manage approved app updates, and guide Jamf device registration. The native **PUSH Admin** companion provides configuration editing, popup previews, catalog listing, and an installed-readiness dashboard.

**Current test release: PUSH engine 1.6.0 + PUSH Admin 0.5.0.** Built for macOS 14 or later, Apple Silicon and Intel. This is an unsigned local test prerelease with ad-hoc signed binaries, not a notarized fleet deployment release.

[Download the current test release](https://github.com/sebastiansantos1986/PUSH/releases/tag/v1.6.0-readiness) · [Source repository](https://github.com/sebastiansantos1986/PUSH) · [Installation](Installation)

## Start here

1. Quit PUSH Admin and let any active PUSH command finish.
2. Install **PUSH-Readiness-0.5.0.pkg** from the release page. It includes the engine and companion.
3. Open **Applications → PUSH Admin → Readiness**.
4. Review the installed policy and saved evidence before enabling monitoring.

Installation preserves existing settings and credentials, backs up previous files, and leaves **both monitors paused**. It does not launch PUSH, register a Mac, update apps, download macOS, or restart the Mac.

## Documentation

| Page | What you will find |
| --- | --- |
| [Installation](Installation) | Downloads, installation, building and package preservation |
| [PUSH Admin](PUSH-Admin) | Drafts, configuration editing, catalog and branding |
| [Readiness & Next Action](Readiness) | Monitoring health, saved evidence and next steps |
| [Configuration](Configuration) | Setup-once policy, hourly reminders and YAML deadline overrides |
| [User Experience](User-Experience) | Toasts, scheduling, appearance and button behavior |
| [CLI Reference](CLI-Reference) | Read-only, preview, discovery and live-action commands |
| [App Updates](App-Updates) | Approved Chrome, Firefox and VS Code updates |
| [Entra Registration](Entra-Registration) | Local evidence, reminder stages and Self Service workflow |
| [Apple Silicon Setup](Apple-Silicon-Setup) | Managed authorization without end-user password capture |
| [Jamf Integration](Jamf-Integration) | Enrollment, local reporting and existing integration scripts |
| [Testing](Testing) | Safe previews and release verification limits |
| [Troubleshooting](Troubleshooting) | Missing reminders, hidden popups and saved-state issues |

## What changed from the older wiki

- End-user password capture and password-prompt fallback are disabled. Missing unattended authorization is an IT setup issue.
- Discovery can follow eligible new releases when administrators opt into tracking. YAML deadlines remain authoritative overrides.
- Manual popup commands simulate responses instead of starting upgrades. Live notifications remain separate actions.
- Approved third-party app management and registration reminders are opt-in modules.
- Readiness distinguishes loaded, paused, missing, unknown, unfinished and overdue monitoring. A saved due date does not prove that a service is running.

## Verification

The current release passed **242 engine regression checks and 182 companion offline checks**. Release builds and installer contents were inspected. These results do not establish live update, registration or visual behavior. No package was installed and no app, live update, registration, upgrade or restart was run during that verification.

Older screenshots in this wiki depict historical layouts. Git history retains earlier documentation; the current pages describe 1.6.0 / 0.5.0.
