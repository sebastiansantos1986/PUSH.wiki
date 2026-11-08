# Deployment Profiles

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

Profiles accompany the client but must be scoped through MDM separately. A package cannot silently install MDM-only approval payloads, enroll a Mac or create bootstrap tokens.

## Baseline profiles

- **JamfCheckIn Notifications:** exact bundle identifier `com.sebastianitconsulting.jamfcheckin`, banners/Notification Center enabled, lock-screen display off. Replace older conflicting notification profiles.
- **PUSH Background Items:** exact JamfCheckIn app/login-agent and PUSH macOS/registration service identities. Optional Team ID constraints must match actual signing. No team-wide/prefix rules.

Background approval does not install a missing service or prove its heartbeat. Native notifications and PUSH custom popup windows have different delivery paths; approval cannot guarantee visibility through every Focus/session condition.

## Optional gentle restart

Uptime restart enforcement uses a restricted System Events AppleEvent. Admin can generate a sender-path/code-requirement approval only after inspecting a valid Developer ID Application-signed `push-cli`. The receiver is Apple's signed `com.apple.systemevents`.

For the all-in-one builder, the embedded client executable must match that selected identity, requirement and hash. The local ad-hoc client cannot satisfy this production approval. Validate TCC attribution on an enrolled pilot before enabling restart enforcement.

No broad Full Disk Access, Accessibility, Screen Recording or camera/microphone grant is included. Optional diagnostic issues need evidence-based investigation; ordinary file permissions and Keychain ACLs are not repaired by broad privacy grants.

## Apple references

- [Service Management schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.servicemanagement.yaml)
- [Notifications schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.notificationsettings.yaml)
- [PPPC schema](https://github.com/apple/device-management/blob/release/mdm/profiles/com.apple.TCC.configuration-profile-policy.yaml)
