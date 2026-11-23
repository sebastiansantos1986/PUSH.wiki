# PUSH — Proactive Update Scheduling Helper

**By Sebastian Santos** · PUSH Client **1.16.7** / PUSH Admin **1.16.11**

Build reviewed macOS workflows with a guided admin console, customized user messages and safe simulation. Choose required reminders/enforcement, optional Jamf Self Service upgrades, or a combined deployment.

[Current pilot prerelease](https://github.com/sebastiansantos1986/PUSH/releases/tag/v1.16.7-admin-1.16.11) · [Source](https://github.com/sebastiansantos1986/PUSH) · [Verification](https://github.com/sebastiansantos1986/PUSH/blob/main/docs/VERIFICATION-1.16.7.md)

## Start here

1. Install PUSH Admin on the IT Mac. It includes the matching client and verified Mist package for export.
2. Use Create Workflow for a required campaign, or Jamf Self Service for optional upgrade offers.
3. Customize wording, icons and presentation; simulate before building.
4. For Jamf publishing, connect your API client, select an approved pilot, build/review and publish with policies disabled.
5. Inspect names/IDs and scope, then explicitly enable the pilot.
6. Test the real user authorization, download, preparation and reboot journey on a compatible managed Mac.

Employee packages contain PUSH CLI/UI; they do not deploy PUSH Admin or JamfCheckIn. Existing JamfCheckIn source is retained separately and installed copies are left in place.

## Current verification status

562 client checks and 707 Admin/export checks pass. Intel/Apple Silicon builds and embedded package identity are verified locally. Local packages use ad-hoc code signatures and unsigned installer packages. The latest Apple nested-resource handling still needs the actual pilot upgrade/restart test; automated tests and an enabled policy are not proof of OS upgrade completion.

See [[Self Service]], [[Installation]], [[PUSH Admin]], [[Jamf Integration]], [[Testing]] and [[Troubleshooting]].
