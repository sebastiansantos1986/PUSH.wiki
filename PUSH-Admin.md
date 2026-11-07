# PUSH Admin

PUSH Admin 0.5.0 is the native companion for setup, previews and local readiness. Developer: Sebastian Santos.

## Set up once

1. Open `/Applications/PUSH Admin.app`.
2. Review **Readiness** for the installed policy and actual service status.
3. Import existing YAML or work with a configuration draft.
4. Set branding, release-tracking policy, working hours, deadlines and the optional modules you want.
5. Use **Popup Studio** to review appearance and simulated button responses.
6. Validate and export the YAML, or explicitly apply it through **Deployment**.
7. Review the installed policy before enabling monitoring.

**Editing a draft does not change installed policy.** Applying a configuration and enabling schedules are separate operations. Fresh drafts begin with dry-run enabled and automation disabled. Importing or preserving an older configuration can retain live installation choices.

## Pages

| Page | Purpose |
| --- | --- |
| Readiness | Passive snapshot of installed settings, saved results and service status |
| Overview | Setup overview and shortcuts |
| macOS Releases | List compatible stable installers through Mist and select a target for the draft |
| Configuration | Review supported fields and validation |
| App Updates | Select approved apps, policies, saved results and a simulated grouped toast |
| Entra Registration | Configure Self Service policy, inspect saved current-user status and preview four stages |
| Popup Studio | Preview popup states, appearance, custom icons and button responses |
| Deployment | Apply reviewed configuration and explicitly change monitoring |

## Catalog behavior

At startup, Admin lists stable installers compatible with this Mac using an installed `mist-cli`. Catalog listing does not download an installer. Catalog Refresh can access the network; **Readiness Refresh is a separate local-only operation**.

Selecting a release updates the draft, not the live installed target. Catalog failure is not proof that the Mac is current; review the cached-result label and timestamp.

## Custom logo and appearance

In Popup Studio, click the popup icon or **Choose preview image…**. The selected image appears directly in the preview. Review solid/frosted background choices and opacity in the draft. Actual translucency depends on the system appearance and accessibility settings; inspect it on your test Mac.

A preview image does not reach managed Macs merely because it looks correct in Studio. Apply/export the configuration and deploy the referenced asset. Admin's apply flow can stage its selected popup logo with the configuration.

## Safe previews and live setup

Studio buttons are simulated. They do not upgrade macOS, update apps, register a device or restart the Mac. Copy check command only copies text. Applying configuration or enabling monitoring requires administrator authorization and affects the installed setup.

The policy disables end-user password capture. An administrator's setup authorization is separate from an end-user credential prompt during unattended operation.

See [Readiness](Readiness), [Configuration](Configuration) and [Testing](Testing).
