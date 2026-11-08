# Troubleshooting

Developer: Sebastian Santos · PUSH engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

Start with **PUSH Admin → Readiness → Refresh**. It reads local information only. Review whether a result is installed policy, saved evidence or an actual service observation before choosing the next action.

## No hourly toast

1. Confirm the installed version and Readiness monitor status.
2. A missing or paused monitor cannot deliver a due reminder. The test installer intentionally pauses both monitors.
3. Confirm automatic macOS policy is enabled and global dry-run is off only when you intend live behavior.
4. Check working hours/weekdays, meeting restrictions, the logged-in session and installation activity.
5. Review the next toast and full-prompt times. The daily full prompt can take precedence and reset the next toast.

A saved “Now (due)” value is eligibility, not evidence that a popup was delivered. Enabling monitoring can activate automatic installation policy too; inspect the deadline/settings first.

## Monitor says unknown or overdue

Unknown means the service query could not establish the state; it is not equivalent to stopped. Overdue means a loaded service lacks a recent scheduled result. Manual checks do not refresh that background history.

Loaded · not yet verified is expected before a new 1.6.0 scheduled result is recorded. If it persists beyond the expected interval, inspect saved check reasons and logs. A service plist alone is not confirmation that launchd loaded it.

## Popup command waits, but no window appears

Use a local, logged-in graphical session. Verify `push-ui.app` is installed beside the current CLI under `/Library/Management/PUSH`. Run one manual preview at a time; preview launches can close an existing PUSH popup.

The current launcher has bounded startup/response waits and records failures separately from choices. Use the current package rather than combining an old UI binary with a new CLI. Inspect recent logs:

```bash
sudo /Library/Management/PUSH/push-cli log show --lines 100
```

Do not diagnose it by starting `auto-check --force`; that can perform real deadline actions.

## Later reports Install, or Schedule reports toast timeout

Those responses were addressed in the updated button mapping and popup flow. Confirm version 1.6.0 and reinstall the matching current CLI/UI pair if necessary. Re-test with `popup toast` or `popup softNudge`, not a live notification. Record the exact state, clicked button and CLI response. A Schedule choice belongs to the reminder picker; toast timeout is a separate result.

## Awaiting reboot verification

PUSH can retain staging metadata after an installer completes while waiting to verify the OS after reboot. A force command does not bypass this protection. Check installation activity and the intended target with IT before retrying. Do not blindly delete state or reset installation flags just to make another workflow start.

Corrupt saved installation state blocks action paths rather than silently treating the Mac as idle. Restore an appropriate backup after inspecting the cause; Readiness itself does not repair or overwrite state.

## Password prompt

PUSH disables end-user password-capture fallback. Terminal `sudo`, package installation and an administrator's explicit apply/provisioning action can still require admin authorization. Those are separate contexts.

If an automatic credential diagnostic presents a Keychain dialog, cancel it, confirm the installed version and report the command. Current runtime Keychain operations are noninteractive; do not solve the issue by adding plaintext credentials to YAML. See [Apple Silicon Setup](Apple-Silicon-Setup).

## Entra disabled, missing field or Not applicable

- Enable the module in the draft/apply flow, or use `config set entra.enabled true` for a deliberate installed-policy edit.
- Current `config set` supports adding known missing sections and fields with a backup. Unsupported keys/types are rejected.
- Not applicable on an unenrolled Mac is expected. Test appearance with `entra preview --stage 1`.
- Setup missing / unable to verify means IT prerequisites need review; do not repeatedly force notifications.
- Registration detected locally does not mean cloud compliance was checked.

## App updates do not run

Review approvals, saved skipped/failed reasons, global dry-run, open apps and provider readiness. Missing apps are not installed; open apps are not force-quit. The provider must be administrator-managed, and the engine must validate the installed app/publisher. Readiness only checks provider-file presence and saved results. See [App Updates](App-Updates).

## Deadline seems wrong

A nonempty YAML `update.deadline` is authoritative, including when an older expired value was preserved. Clear/change it deliberately to use automatic grace periods. Generated deadlines are target-specific. Discovery does not erase an explicit administrator override.

## Diagnostic paths

| Data | Path under `/Library/Management/PUSH` |
| --- | --- |
| Managed config | `config.yaml` (or supported JSON configuration) |
| macOS state | `state.json` |
| App results | `apps-state.json` |
| Registration history | `entra-state.json` |
| Isolated registration lab history | `entra-test-state.json` |
| Passive check/monitor observations | `health/` |
| Main log | `logs/push.log` |

Previous-package backups are under `/Library/Management/PUSH-backups`; configuration-edit backups are under `config-backups`. Keep logs/state private when they identify users or your environment. Copy summary is intended for a concise readiness report; it does not run a fresh check.

## Complete package and startup

Generic client installation preserves existing YAML and pauses monitoring; configured installation replaces reviewed YAML and uses the selected paused/live mode. Live configured jobs wait five minutes for the first check. Read `configured-activation.json`, service status and scheduled results rather than assuming install success means active monitoring. An expired explicit deadline can apply to new targets until cleared. Missing authorization is an IT setup result, not a user-password prompt. JamfCheckIn starts at next login or can be opened manually after install.
