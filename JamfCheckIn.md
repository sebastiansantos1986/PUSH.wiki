> Current release note: JamfCheckIn source is retained separately. PUSH Client 1.16.7 and Admin-exported employee packages do not deploy or replace it. The historical integration notes below are not current package installation instructions.

# JamfCheckIn integration

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

JamfCheckIn remains the employee menu app. Its existing device/check-in/inventory features are retained; the PUSH card adds managed target/deadline, next toast, saved progress/failures and eligible recovery countdowns.

**Request update now** sends a short-lived typed request bound to the logged-in user and configured target through a private user-owned channel. Root rechecks live policy, ownership, target, expiry and installation safety. Unsupported, stale or changed-target requests are rejected. No user password is collected for PUSH requests.

Requests wait until a worker check, normally five minutes; active prompts/work can delay processing. Use **Show current PUSH notice** to respond to an existing recovery window immediately. An acknowledgement is not a successful installation.

Reminder requests cannot postpone a passed deadline or hourly toast. Dry-run, paused/unknown monitoring, compliant state and pending reboot verification disable update requests.

`ui.menuBarEnabled` controls the PUSH card, not unrelated JamfCheckIn features. The client login agent opens JamfCheckIn at the next graphical login, or users can open it after installation. Its configured login startup is shown as deployment-managed. Existing Jamf check-in/inventory administrator actions remain separate and may request administrator approval.

The former standalone PUSH Status app/agent is backed up and retired by the current client migration. No second menu app is installed.
