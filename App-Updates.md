# Approved App Updates

Developer: Sebastian Santos · PUSH engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

App management is opt-in. Current supported app IDs:

| ID | Supported installed app |
| --- | --- |
| `chrome` | Google Chrome stable |
| `firefox` | Firefox release channel, excluding ESR/custom channels |
| `vscode` | Visual Studio Code stable |

PUSH manages approved system-wide copies in `/Applications`. It does not install missing apps. App Store receipts, unexpected bundle identities, unverified publishers/signatures and unsupported channels are skipped.

## Configure in Admin

Open App Updates, select approvals, enable app management in the draft, and review reminders, deadlines and whether **closed apps** may update automatically. Automatic closed-app updates are off in new drafts. Apply the reviewed draft and activate monitoring separately.

Example fields, merged into one existing `apps` section:

```yaml
apps:
  enabled: true
  approved: "chrome,firefox,vscode"
  autoUpdateClosed: false
  notifyHourly: true
  graceDays: 7
  deadline: ""
  chromeDeadline: ""
  firefoxDeadline: ""
  vscodeDeadline: ""
  installomatorPath: "/usr/local/Installomator/Installomator.sh"
```

Global `debug.dryRun` still applies. The shared macOS/app monitor can run other enabled OS policy too; review both before activation.

## Checks, previews and actual updates

```bash
/Library/Management/PUSH/push-cli apps status
sudo /Library/Management/PUSH/push-cli apps preview
sudo /Library/Management/PUSH/push-cli apps check
```

Status reads saved results. Preview is simulated. Check reads approved installed apps and public vendor version metadata, then saves results; it does not invoke Installomator or download app installers.

`apps notify` is a **live** grouped toast; choosing Update Closed Apps can update real apps. `apps update chrome` or `apps update all` are **real update requests**, not previews. Append `--dry-run` to check/update actions for no vendor queries or changes.

## Installomator provider

Actual app updates require a separately installed, administrator-managed [Installomator](https://github.com/Installomator/Installomator) provider. It is not bundled or automatically installed by this PUSH package. The default script path is shown above.

The engine requires protected administrator-owned paths and approved fixed labels before execution. Provider-file presence in Readiness does not certify these checks passed.

## Open apps and deadlines

PUSH leaves open apps running. It does not force-quit or reopen them, even with `--force`. Save work and close the app before an actual update request. Approval, publisher, provider and competing-installer checks remain required.

Per-app deadline overrides take priority over `apps.deadline`, then `graceDays` from first detection. App deadlines are independent of the macOS deadline. A deadline does not force an open app to close. If automatic closed-app updates are enabled, eligible apps can update before their deadline; otherwise installation requires an explicit request.

Saved results live in `apps-state.json`. Failures are recorded, automatic retries back off, and success requires verification of the installed publisher/version rather than an exit code alone. Readiness and the Admin app page only refresh saved results.
