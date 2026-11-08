# Readiness & Next Action

Developer: Sebastian Santos · PUSH engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

Available in PUSH Admin 0.5.0 with engine 1.6.0.

Open **Applications → PUSH Admin → Readiness**. This is the new default page. It displays the installed policy separately from the unsaved configuration draft.

## What Refresh does

Refresh reads installed configuration, saved state, passive check history, and the two known launchd service states. It does not run detection, query vendors, access Keychain, launch prompts, perform registration or change monitors. A result timestamp tells you when evidence was saved; refreshing does not make that evidence a new check.

The companion's startup Mist catalog check remains separate from this operation.

## Understand monitoring status

| Status | Meaning and next step |
| --- | --- |
| Paused | An explicit pause was recorded and the service is not loaded. Review policy before enabling. |
| Missing | No loaded service or definition was found. A due toast cannot display without scheduling. |
| Installed, not loaded | A plist exists but the system service is not loaded. Review Deployment. |
| State unknown | Service status could not be read. This is not proof of running or stopped monitoring. |
| Loaded · not yet verified | The service is loaded, but no scheduled heartbeat is available. Review after its next interval. |
| Check running / Waiting for response | Current service/process state and recorded phase indicate active work. |
| Monitor loaded | The service is loaded and available scheduled history is recent. Eligibility still applies. |
| Overdue | The service is loaded but its scheduled result is older than the expected tolerance. Review history and logs. |
| Last check unfinished / Check needs attention | Saved work did not finish or recorded an error. Review that reason before retrying. |
| Loaded · review setup | The live service disagrees with its definition or a saved pause request. Review setup. |

Manual observations never substitute for scheduled heartbeat evidence. Engine 1.6.0 starts recording new history when checks run. Older saved state alone cannot verify that background monitoring is healthy.

## Module cards

**macOS:** running version, saved target, effective deadline, earliest toast eligibility, next full-prompt time and installation/reboot state. No saved history remains Not checked. A pending installation is not cleared by the dashboard.

**Apps:** approved IDs, saved pending count, reminder eligibility, closed-app policy and provider-file presence. Presence of Installomator does not certify trust; the engine performs ownership/path checks before execution. Refresh does not inventory or update apps.

**Entra:** current-user saved local evidence, last-check time, monitor and next relevant setup action. An unenrolled production result is inactive; a locally registered result suppresses registration nudges. Cloud compliance remains Not assessed.

## Eligibility is not a delivery promise

Saved dates and working hours give the earliest permitted time. The next scheduled check still evaluates meetings, user/session availability, other prompts and installation activity. A full prompt can take priority over a toast. Disabled policy and dry-run mode prevent live actions.

After installing the local-test package, both schedules should report Paused. Enabling a schedule is a separate live operation under Deployment.

## Next steps

Review setup navigates to the relevant page. Copy check command puts text on the clipboard for you to review and run yourself. Copy summary provides a local readiness summary for troubleshooting.
