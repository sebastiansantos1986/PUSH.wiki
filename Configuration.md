# Configuration

Developer: Sebastian Santos · PUSH engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

PUSH uses `/Library/Management/PUSH/config.yaml` for managed YAML. PUSH Admin can import, validate, edit, export and apply a draft. Readiness reports installed settings, not that draft.

Start with the repository's [safe example](https://github.com/sebastiansantos1986/PUSH/blob/main/config.yaml) or a new Admin draft. Fresh setup disables automation and enables dry-run. **Engine fallback values for omitted keys are not the same as fresh-draft defaults**; review an imported/preserved configuration before activating it.

## Configuration sections

| Section | Purpose |
| --- | --- |
| `update` | Target, explicit/generated deadlines, deferrals and install-after-deadline choices |
| `auto` | Enable automatic checks, opt into ongoing discovery, release policy and grace periods |
| `schedule` | Working hours, weekdays, meeting/screen-share and VPN policy |
| `ui` / `toast` | Branding, text, icons, popup/background appearance and toast presentation |
| `preflight` | Disk, power, network and installation prerequisites |
| `ddm` | Coordination with managed update declarations |
| `auth` / `jamf` / `laps` | Managed authorization and reporting integration; keep secrets out of YAML |
| `uptime` | Independent uptime/restart reminder policy |
| `apps` | Explicit third-party app approvals, reminder/install policy and deadlines |
| `entra` | Opt-in Jamf registration nudges, policy ID and working hours |
| `debug` / `logging` | Dry-run, test timing overrides and log rotation |

The current [engine model/parser](https://github.com/sebastiansantos1986/PUSH/blob/main/push-cli/CLIConfig.swift) and [Admin field definitions](https://github.com/sebastiansantos1986/PUSH/blob/main/PUSH-Admin/Sources/ConfigModel.swift) are the detailed reference for supported keys. Avoid duplicate sections, flow-style YAML, anchors and tags.

## Setup-once release tracking

Admin's automatic-detection presets can stay within the current major release or permit compatible major upgrades. Enable tracking explicitly if you want discovery to continue after the saved target is met.

Merge these into the corresponding existing sections; this example configures discovery but keeps the setup in dry-run mode:

```yaml
auto:
  enabled: true
  trackLatest: true
  minorOnly: true
  useMist: true
  skipBetas: true
  minorDeadlineDays: 7
  majorDeadlineDays: 14
  autoInstallNonSystemUpdates: false
update:
  deadline: ""
  toastIntervalSeconds: 3600
  autoInstallAfterDeadline: false
  silentInstallAfterDeadline: false
schedule:
  respectAlertWindow: false
  alertStartHour: 8
  alertEndHour: 18
  skipWeekends: true
  skipDuringMeetings: true
  skipInstallDuringScreenShare: true
debug:
  dryRun: true
```

Set `minorOnly: false` to permit compatible major upgrades. Disabling dry-run and enabling a monitor are deliberate live-activation steps. Existing configurations without `trackLatest` retain their configured-target behavior.

## Deadline priority

1. A nonempty **`update.deadline`** is the administrator's YAML override.
2. Otherwise, PUSH uses its generated `update.automaticDeadline` only when `automaticDeadlineTarget` matches the selected target.

Use an ISO 8601 timestamp including its time zone, for example `2026-12-01T18:00:00Z`. The explicit override survives discovery of another target. Clear it with an empty string to return to automatic grace periods. Invalid explicit deadlines block update actions.

Generated deadlines remain stable across repeat successful detections of the same target. Grace-period changes affect newly discovered targets. PUSH maintains the generated fields; an expired explicit override remains authoritative until you change it.

## Hourly toast reminders

`update.toastIntervalSeconds: 3600` controls toast eligibility between full prompts. The full-prompt schedule is daily in this engine. `debug.testToastIntervalMinutes` and `debug.testNudgeIntervalMinutes` override timing for tests when greater than zero.

Actual delivery also requires a loaded monitor, enabled live policy, an eligible session, allowed hours and no conflicting work. A missing schedule does not become active because status says the next toast is due. See [Readiness](Readiness).

## Make a targeted edit

```bash
sudo /Library/Management/PUSH/push-cli config set entra.enabled true
/Library/Management/PUSH/push-cli config get entra.enabled
/Library/Management/PUSH/push-cli config validate
```

`config set` can add supported missing fields/sections to older YAML. It writes a previous-configuration backup and rejects unsupported keys/types. It changes the installed file; it is not an Admin draft edit. Review module dependencies and global dry-run before expecting live behavior.

Do not store user/admin passwords or API secrets in YAML or shell arguments. See [Apple Silicon Setup](Apple-Silicon-Setup). App and registration policy examples are on their dedicated pages.

## Current recovery, wallpaper and menu settings

See [Deadline Recovery](Deadline-Recovery), [Wallpaper and History](Wallpaper-and-History), and [JamfCheckIn](JamfCheckIn). `schedule.respectAlertWindow` defaults false for fresh policy: saved working hours/weekdays apply only when enabled. Meeting/session/installer gates remain separate. Explicit YAML deadline overrides persist until deliberately cleared.

Configured packages replace YAML after backup; generic clients preserve it. See [Configured Client Builder](Configured-Client-Builder).
