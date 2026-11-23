# Troubleshooting

Developer: Sebastian Santos · Client 1.16.7 / Admin 1.16.11

## Reminders are missing

Check auto.enabled, daemon installation/running state, the target’s compliance, next-toast/next-nudge times, meeting policy, alert hours and the logged-in session. A running daemon does not override a disabled automatic-check policy. Optional Self Service offers do not install a reminder campaign.

## Self Service prerequisite fails

Check the installed CLI/UI version, protected paths, Mist version, installer receipts and the policy receipt. Current offers repair old/missing/damaged prerequisites on demand. Inspect obsolete downgrade policies if an older CLI returns after installation. Do not routinely uninstall or reset Jamf history.

## Installer downloaded but PUSH cannot find it

Use 1.16.6 or later. Discovery checks the managed download cache and Applications both before and after every download method, and matches product metadata. The 1.16.5 post-download Applications-only lookup was corrected.

## SharedSupport ownership rejection

Use 1.16.5 or later. The exact SharedSupport directory and disk image extracted with _unknown uid 99 can be repaired inside the protected cache. Unexpected user ownership, escaping links or other unsafe entries remain rejected.

## Custom omit rules on Apple installer components

Use 1.16.7 or later for the nested-component correction. The exact resource-format error is handled for the outer Apple InstallAssistant and nested Apple components while Apple-anchored executable validation remains required. startosinstall remains strict. Other signature errors stop the request; the log identifies the file and status. Do not disable Gatekeeper, re-sign Apple installers or remove signature checks to force an upgrade.

## Password or preparation failure

Authorization accepted means PUSH obtained credentials; it does not prove an installer was started. Validation can stop the request before credentials are handed over. Review the next log entries for the actual failing stage. Cancellation or unavailable valid authorization prevents installation.

The final nested-resource fix still needs the real test Mac’s upgrade/restart verification. See [[Testing]] and [the current release notes](https://github.com/sebastiansantos1986/PUSH/blob/main/docs/RELEASE-NOTES-1.16.7-ADMIN-1.16.11.md).

## Self Service still runs Client 1.16.6

Admin 1.16.11 fixes a generated-script version comparison that previously accepted 1.16.3 while displaying a 1.16.7 requirement. A 1.16.6 client could skip the updated prerequisite package. Rebuild/review/publish the existing workflow to update its Jamf script. Merely uploading a new package or installing Admin does not change the old script. The corrected script requires repair for 1.16.6 and stops if repair leaves that old version installed.
