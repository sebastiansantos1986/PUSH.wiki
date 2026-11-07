# Entra Registration Reminders

This opt-in module supports the **legacy Jamf Self Service device-registration workflow**, not Self Service+. Developer: Sebastian Santos.

It reads the active user's local Jamf registration preference (`com.jamf.management.jamfAAD.plist`, `have_an_Azure_id`). This is advisory local evidence. It does not establish a particular tenant's cloud registration, Intune compliance or authorization. **Cloud compliance is always Not assessed.**

## Production prerequisites

The Mac must be MDM enrolled and have the supported, trusted Jamf binary, Microsoft Company Portal and legacy Jamf Self Service apps. Missing or unverifiable setup is an IT action, not a reason to repeatedly nag users.

| Result | Meaning |
| --- | --- |
| `localRegistered` | Local registration evidence detected; suppress registration nudges |
| `needsRegistration` | Required setup exists but local evidence is absent/incomplete |
| `verificationUnavailable` | Evidence/enrollment could not be reliably interpreted |
| `setupMissing` | A required dependency or trusted setup is missing |
| `notApplicable` | Mac is not enrolled; production reminders stay inactive |

On an unenrolled test Mac, Not applicable is expected. Use preview to test the UI; do not change real detection state to manufacture a production prompt.

## Preview and check

```bash
sudo /Library/Management/PUSH/push-cli entra preview --stage 1
sudo /Library/Management/PUSH/push-cli entra preview --stage 4
sudo /Library/Management/PUSH/push-cli entra check
/Library/Management/PUSH/push-cli entra status
```

Preview is simulated and does not open Self Service, register the Mac or change production counters. Check refreshes local evidence/state without a popup, Self Service launch or Jamf recon. Status is cached; inspect its timestamp.

## Configure an enrolled test Mac

Use Admin's Entra Registration page to set the policy ID, paths, working hours and support details. Review global dry-run and other enabled modules before applying.

```yaml
entra:
  enabled: true
  policyID: "876"
  startHour: 8
  endHour: 18
  weekdaysOnly: true
  skipMeetings: true
  reconOnRegistration: true
  selfServicePath: "/Applications/Self Service.app"
  companyPortalPath: "/Applications/Company Portal.app"
  jamfBinaryPath: "/usr/local/bin/jamf"
  message: ""
```

Replace 876 with your environment's registration policy ID. Blank message uses stage-aware text. Disable any previous independent registration reminder policy before enabling this module so users do not receive duplicate reminders; PUSH does not edit those Jamf policies for you.

## Stages and button meaning

| Explicit Later clicks | Stage | Maximum attempts/day | Minimum gap |
| --- | --- | --- | --- |
| 0–3 | 1 | 2 | 4 hours |
| 4–7 | 2 | 3 | 3 hours |
| 8–11 | 3 | 4 | 2 hours |
| 12+ | 4 | 6 | 90 minutes |

Only explicit Later advances escalation. Close, timeout, Register Now clicks and Self Service opens have separate counters. Attempts are budgeted before showing a window, so failures do not create unbounded prompting. Working hours, meetings, other windows and installation activity can defer prompts.

Register Now opens `jamfselfservice://content?entity=policy&id=876&action=view` as the active user, using your configured ID. Opening the policy does not mark registration complete. The user follows the managed workflow, which can require normal Microsoft sign-in/MFA; PUSH does not collect those credentials.

Subsequent checks revalidate local evidence. Optional recon runs separately after a detected registration transition; failed inventory sync retries with backoff and does not re-trigger registration prompts.

## Independent monitor

On an enrolled test Mac, after validating policy, this is a **live activation**:

```bash
sudo /Library/Management/PUSH/push-cli entra install-daemon
```

It checks every five minutes and can prompt immediately when eligible. It does not enable the macOS/app monitor. To pause only registration monitoring:

```bash
sudo /Library/Management/PUSH/push-cli entra uninstall-daemon
```

General `uninstall-daemon` pauses both monitors. Admin Deployment can activate the regular monitor and the enabled registration monitor; review its installed-policy confirmation.

Production history is in `entra-state.json`, scoped by UID and matching user name. The explicit lab `--test` mode uses `entra-test-state.json` with shortened timing and simulated external actions; it is not production enrollment evidence. Simple stage previews are the clearest way to test appearance.
