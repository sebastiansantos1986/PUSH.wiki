# CLI Reference

Current binary: `/Library/Management/PUSH/push-cli`, version **1.6.0**. Developer: Sebastian Santos.

The tables below omit the common binary prefix for readability. Use the full installed path to avoid accidentally invoking an older copy. `--help` lists the implementation's complete command surface. The effects below matter more than a command's name.

## Local reports and configuration reads

| Command | Effect |
| --- | --- |
| `--version` / `--help` | Version/help; no workflow starts |
| `status` | Compliance, policy, schedule and authorization status |
| `check` | Compliance exit code: 0 compliant, 1 update needed, 2 error |
| `report --json` / `report --csv` | Compliance report |
| `config get <key>` / `config validate` | Read/validate configuration |
| `config show` | Prints configuration; review for environment/private content before sharing |
| `apps status` | Approved policy/provider readiness and saved app results |
| `entra status` / `--json` / `--ea` | Saved current-user local registration result; no cloud assessment |
| `reboot status` | Uptime/restart policy and state |
| `log show --lines 100` / `log tail` | Recent or streaming logs |
| `auth show` / `jamf show-laps` | Configured credential status; not a password dump |
| `debug status` | Current dry-run setting |

Readiness Refresh is narrower: local files plus two known service queries, with no Keychain access or active diagnostics.

## Safe manual UI previews

Use `sudo` where needed for the installed UI/session launcher:

```bash
sudo /Library/Management/PUSH/push-cli popup toast
sudo /Library/Management/PUSH/push-cli popup softNudge
sudo /Library/Management/PUSH/push-cli popup hardBlock
sudo /Library/Management/PUSH/push-cli popup downloading --download-progress 0.42
sudo /Library/Management/PUSH/push-cli popup preflightDisk --disk-available 8.5 --disk-required 25
sudo /Library/Management/PUSH/push-cli popup preflightPower
sudo /Library/Management/PUSH/push-cli popup installing
sudo /Library/Management/PUSH/push-cli popup rebooting
sudo /Library/Management/PUSH/push-cli popup rebootNudge
sudo /Library/Management/PUSH/push-cli popup rebootForce
sudo /Library/Management/PUSH/push-cli popup compliant
sudo /Library/Management/PUSH/push-cli popup error --error "Preview only"
sudo /Library/Management/PUSH/push-cli apps preview
sudo /Library/Management/PUSH/push-cli entra preview --stage 1
```

Manual popup commands use simulated action mode. They do not invoke installation, registration or a restart. Entra supports stages 1–4. `passwordPrompt` is disabled by policy. Appearance overrides include `--background-style solid|frosted` and `--background-opacity 55…100` on manual popup commands.

## Discovery, notification and force commands

| Command | Effect |
| --- | --- |
| `check-now` / `force check` | Discover/save an eligible target/deadline; no popup or installation |
| `notify-now` / `force notify` | Discover and show a live update prompt; choosing Install can request real installation |
| `install-now` / `force install` | Real installation request; may download macOS and lead to restart |
| `auto-check` | Normal live policy, including enabled app scheduling, discovery, reminders and deadline enforcement |
| `auto-check --force` | Overrides macOS reminder timing/hours while retaining safety checks; normal deadline policy can install |
| `apps check` | Query approved installed apps/vendor metadata and save results; no app installation |
| `apps notify` | Live grouped toast; Update Closed Apps can install app updates |
| `apps update <chrome|firefox|vscode|all>` | Real update request for eligible approved closed apps |
| `entra check` | Refresh local evidence/state; no popup, Self Service opening or recon |
| `entra notify` | Live reminder when needed/eligible; Register Now opens the configured Self Service policy |
| `entra notify --force` | Overrides reminder timing, not production registration/setup checks |

Use administrator authorization for action commands. Append `--dry-run` to the discovery/update/module check/notify actions for no active checks or changes. Global `debug.dryRun` is still respected. Force does not bypass authorization, target/installer validation, app approvals, open-app checks, production registration prerequisites or pending-install verification.

## Deliberate configuration and monitor changes

| Command | Effect |
| --- | --- |
| `config set <key> <value>` | Update supported scalar; add missing supported section/field; back up prior YAML |
| `install-daemon --interval 1h` | Load macOS/app monitor; also enables registration monitor when configured; checks can run immediately |
| `uninstall-daemon` | Pause/remove both monitors; installed-path CLI remains available |
| `entra install-daemon` | Load only the separate five-minute registration monitor |
| `entra uninstall-daemon` | Pause only registration monitoring |
| `debug on` / `debug off` | Enable/disable global dry-run; disabling it changes what subsequent actions can do |
| `auth set-password --account <managed-account>` | IT provisions a managed credential with hidden input into System Keychain |
| `auth clear` | Remove the managed credential |
| `jamf set-laps-secret` / `jamf clear-laps-secret` | Provision/remove LAPS API secret |

Review the installed policy before enabling a schedule. Default macOS/app interval is one hour; Entra uses an independent 300-second service. The installer does not enable either service.

## Other live/maintenance commands

`install`, `download`, `install-extras`, `install-safari`, `mdm push`, `mdm download`, `mdm recon`, `mdm fix-swu`, `jamf test-laps`, `self-update`, `grace grant|revoke`, `reset`, `reset --install`, `reset --deferrals-only` and log clearing can perform real work or alter state. They are not visual-test commands.

`mdm check` is a management diagnostic. `self-update --check` can contact the configured update source. The HTML `dashboard` command generates an output file; `--open` opens it in a browser. These differ from the native passive Readiness page.

Live `reboot nudge`, `reboot force` and `reboot now --confirm` belong to operational restart workflows. Use `popup rebootNudge` / `popup rebootForce` for appearance-only tests. Do not reset installation flags to bypass a pending reboot without investigating the actual installation state.

See [Testing](Testing) for the recommended safe sequence and [Configuration](Configuration) for YAML policy.

## Popup experience release

See [Popup Experience](Popup-Experience) for customizable major-demo/notice windows, personalized banners, standalone notices, Apple hardware checks and the isolated major-only package. Optional upgrades remain simulation-only. Existing required-update windows retain their layouts.
