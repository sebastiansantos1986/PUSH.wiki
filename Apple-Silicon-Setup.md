# Apple Silicon authorization

Developer: Sebastian Santos · Client 1.16.7 / Admin 1.16.11

Upgrade authorization is separate from installing PUSH or approving background/notification settings. Review the endpoint’s management enrollment, bootstrap-token availability and appropriate secure-token/volume-owner authorization for the chosen route.

When enabled, the logged-in user can authorize installation through PUSH’s password prompt. Valid saved login Keychain credentials are reused. Cancellation, invalid credentials or unavailable authorization stops the request. An administrator’s Jamf API client secret is never endpoint upgrade authorization and must not be deployed to employee Macs.

Unattended workflows require valid managed authorization; a profile cannot manufacture a bootstrap token. Status fields describe observed local evidence, not proof of fleet-wide readiness or completed upgrades.

See [[Self Service]], [[Deployment Profiles]] and [[Testing]].
