# Jamf Integration

Developer: Sebastian Santos. This page describes the boundaries of the current 1.6.0 test release.

## Installation versus management setup

The Readiness local-test installer preserves existing configuration and credentials and pauses both monitoring services. It does not enroll a Mac, create Jamf policies/Smart Groups, provision bootstrap authorization or register a user with Microsoft.

Review the installed live policy before enabling monitoring. OS updates, approved app work and Entra registration reminders are separate policy decisions. Enabling the shared macOS/app schedule can activate both enabled modules; enabling the dedicated registration schedule activates only its workflow.

## Reporting

PUSH provides cached status, report commands and existing Jamf integration code. Check result freshness and the relevant console user before interpreting registration data.

```bash
/Library/Management/PUSH/push-cli report --json
/Library/Management/PUSH/push-cli entra status --json
/Library/Management/PUSH/push-cli entra status --ea
```

The registration EA reports **cached current-console-user local evidence**, not tenant/cloud compliance or a multi-user device compliance attestation. A disabled module, missing user or unreadable state must not be interpreted as a successful registration.

An example script-type registration EA body is:

```zsh
#!/bin/zsh
/Library/Management/PUSH/push-cli entra status --ea
```

Authoritative registration/compliance decisions should remain with your managed identity/compliance systems. The module intentionally does not treat arbitrary old marker files, Platform SSO state or Workplace Join certificates as equivalent to this Jamf workflow.

## Registration policy

Configure the intended Self Service registration policy ID in the Entra module; the example default is 876. Validate this against an enrolled test Mac. Register Now opens the policy, not an automatic policy execution or a registration-success flag.

PUSH rechecks current-user local evidence on subsequent monitor cycles and can submit a separate inventory refresh after a detected transition. See [Entra Registration](Entra-Registration) for supported prerequisites, stages and limits.

## Existing repository integrations

The repository preserves earlier helpers under:

- [`jamf-setup`](https://github.com/sebastiansantos1986/PUSH/tree/main/jamf-setup)
- [`jamf-ea-fix`](https://github.com/sebastiansantos1986/PUSH/tree/main/jamf-ea-fix)
- [`PUSH-deployment-fixed`](https://github.com/sebastiansantos1986/PUSH/tree/main/PUSH-deployment-fixed)

These historical deployment/integration flows were not validated against the 1.6.0 local-test package. Review their source, API permissions, target environment and any dry-run output before applying changes. The current test installer is built with `Packaging/build-local-package.sh`, not the historical 1.1.7 package flow.

Keep tenant secrets out of YAML, command arguments, GitHub and support summaries. For managed authorization, use [Apple Silicon Setup](Apple-Silicon-Setup).

## Current deployment path

Use [Configured Client Builder](Configured-Client-Builder) for one client installer, and [Deployment Profiles](Deployment-Profiles) for MDM scope. PUSH Admin is IT-only. [JamfCheckIn](JamfCheckIn) displays saved PUSH status and queues guarded update requests; its existing Jamf administrator actions remain separate.
