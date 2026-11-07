# Testing Without Starting an Upgrade

Current release: **PUSH 1.6.0 / Admin 0.5.0**. Developer: Sebastian Santos.

## 1. Confirm the installed build

```bash
/Library/Management/PUSH/push-cli --version
/Library/Management/PUSH/push-cli status
```

Expected CLI version: `push-cli v1.6.0`. Open Admin → Readiness and refresh its local snapshot. Following the test-package installation, monitoring should remain paused.

## 2. Test appearance and buttons

Use Popup Studio for simulated layouts, logo selection, appearance and button checks. Standalone manual previews can also be run:

```bash
sudo /Library/Management/PUSH/push-cli popup toast
sudo /Library/Management/PUSH/push-cli popup softNudge
sudo /Library/Management/PUSH/push-cli popup hardBlock
sudo /Library/Management/PUSH/push-cli popup rebootNudge
sudo /Library/Management/PUSH/push-cli popup rebootForce
sudo /Library/Management/PUSH/push-cli popup compliant
sudo /Library/Management/PUSH/push-cli popup error --error "PUSH preview — no installation is running."
sudo /Library/Management/PUSH/push-cli apps preview
sudo /Library/Management/PUSH/push-cli entra preview --stage 1
```

These are manual UI previews. Buttons report simulated choices without starting macOS upgrades, app installation, registration or a restart. The `sudo` password, if requested, is Terminal's administrator authorization.

Repeat a preview to exercise each choice:

| Preview | What to check |
| --- | --- |
| Toast | Install and Later return different choices; close and timeout are distinct |
| Full nudge | Schedule opens the reminder picker; Cancel returns; confirming reports a reminder choice |
| Restart | Layout/countdown/button response is simulated |
| App updates | Update Closed Apps is simulated; Later starts no update |
| Entra | Stages 1–4 show expected messaging; Register Now does not open Self Service in preview |
| Branding | Chosen image appears in the popup; text/buttons remain readable in solid/frosted styles |

A preview result of User dismissed means the UI returned a close/dismiss response; it does not by itself prove that every expected interaction was seen. Report a missing window separately.

## 3. Preview discovery actions without running them

```bash
sudo /Library/Management/PUSH/push-cli check-now --dry-run
sudo /Library/Management/PUSH/push-cli force notify --dry-run
sudo /Library/Management/PUSH/push-cli force install --dry-run
sudo /Library/Management/PUSH/push-cli apps check --dry-run
sudo /Library/Management/PUSH/push-cli entra check --dry-run
```

Dry-run actions do not perform discovery, write action state or show live prompts. A dry-run success is not proof that a vendor feed, enrollment check or installation would succeed.

## 4. Choose live checks separately

`check-now`, `apps check` and `entra check` without dry-run perform real discovery/local checks and save state. They are not passive previews. Live notify commands can allow real actions through their buttons. `auto-check --force` evaluates the normal deadline policy and can install; it is not the recommended visual-test command.

Enabling a schedule can run immediately. Live `reboot` commands can restart the Mac. Use the manual `popup` form above when the goal is appearance testing.

## Offline tests from source

From the repository root:

```bash
bash Tests/run-safe-tests.sh
bash PUSH-Admin/Tests/run-safe-tests.sh
```

Release verification recorded **242 engine checks + 182 companion checks = 424**. Builds and package inspections covered versions, scripts, payloads, universal architecture slices, ad-hoc signatures, attribution and checksums. No installed app, live update, registration, upgrade or restart was run as part of that verification. Visual and managed-device integration testing remain for the administrator.
