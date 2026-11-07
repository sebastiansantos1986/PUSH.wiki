# Apple Silicon Setup and Managed Authorization

Current engine: **1.6.0**. Developer: Sebastian Santos.

## No end-user password capture

PUSH disables end-user password prompts and login-password capture fallback. If unattended installation authorization is unavailable, the installation waits for IT setup. A legacy configuration key does not re-enable that fallback.

Administrator authorization for installing a package, applying configuration or invoking `sudo` is separate. Those are deliberate administrator setup actions, not a password dialog presented to users by an automatic update check.

## What to assess

Review the configured installation route, enrollment state, managed authorization and preflight results on an enrolled test Mac. A Secure Token on the console user alone does not establish unattended installation readiness. A stored password without a configured account does not establish it either. The selected OS workflow and management authorization must be appropriate for that Mac.

Readiness itself does not access Keychain or perform enrollment/token detection. CLI status can show saved/configured authorization information; a deliberate `mdm check` performs management diagnostics.

## Administrator-managed account option

Where appropriate for your installation route, an administrator can provision a managed local account credential:

```bash
sudo /Library/Management/PUSH/push-cli auth set-password --account localadmin
/Library/Management/PUSH/push-cli auth show
```

Replace `localadmin` with the intended managed account. The setup command requests the secret with hidden input and stores it in System Keychain; secret bytes do not go into command arguments. This is an explicit IT provisioning action. It does not validate all installation prerequisites or turn an unenrolled Mac into an MDM-managed Mac.

Do not put passwords in YAML, shell history, repository files or deployment command arguments. The provisioning command writes the account reference and removes the corresponding plaintext password field. Runtime Keychain reads are noninteractive; failures must be addressed by IT rather than a user-password fallback.

`auth clear` removes the managed stored credential; run it only as an intended configuration change. Older compatibility commands about user-password storage are not the supported provisioning workflow for this release.

## Jamf LAPS option

PUSH includes an opt-in Jamf LAPS integration. Use a correctly scoped managed API client and provision its secret through the dedicated administrator command:

```bash
sudo /Library/Management/PUSH/push-cli jamf set-laps-secret
/Library/Management/PUSH/push-cli jamf show-laps
```

Account/tenant references belong in configuration; API secrets belong in the supported secret store. `jamf test-laps` performs a real fetch and is a live diagnostic, not a passive dashboard refresh.

## Unenrolled development Macs

Use simulated popups and offline tests on an unenrolled development Mac. Entra production nudges should remain Not applicable. Do not assume a successful preview demonstrates that MDM installation, bootstrap authorization or cloud registration is configured.

See [Jamf Integration](Jamf-Integration) and [Testing](Testing).
