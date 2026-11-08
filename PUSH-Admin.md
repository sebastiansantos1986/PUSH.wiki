# PUSH Admin

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

Install the Admin package only on IT workstations. Employees receive the configured or generic client package instead.

## Guided setup and suggestions

Guided Setup retains drafts and shows rule-based suggestions at the start/review steps. Deployment shows the same suggestions. Each actionable suggestion explains its effect and displays exact changed keys before **Apply to Draft**.

Suggestions cover stable release tracking, hourly toasts, working-hour restrictions, expired/explicit deadlines, missing support contacts, stale/cached catalog information, major/beta choices, dependencies and unattended authorization. Local evidence is labeled as local; it cannot certify every endpoint.

Recommended discovery settings keep explicit deadline overrides, dry-run and automatic-install choices unchanged. They do not silently enable live installation. Clearing an explicit deadline is a separate reviewed action.

## Deployment

**Deployment → Build the complete client installer** creates one package with PUSH, JamfCheckIn, reviewed YAML and staged images. Profiles and a manifest accompany it. Select paused installation or explicitly reviewed live monitoring. Building runs packaging tools only and never installs the output.

See [Configured Client Builder](Configured-Client-Builder) for replacement behavior, five-minute startup delay and signing limits. Advanced split-package export remains available for existing management workflows.

## Existing tools

- Import/validate/edit/export YAML; known plaintext credential fields are omitted. Review custom settings for secrets.
- macOS Releases lists compatible stable installers with Mist at startup/refresh without downloading them.
- Popup Studio and recovery previews simulate actions; they never submit real requests or updates.
- Wallpaper stages custom PNG assets for preview/export, not the current desktop.
- Readiness/Delivery History read installed state separately from the draft.

Applying configuration or changing monitoring locally remains a separate deliberate administrator action. Installing Admin or building a client does not activate PUSH on the admin Mac.

## Popup experience release

See [Popup Experience](Popup-Experience) for customizable major-demo/notice windows, personalized banners, standalone notices, Apple hardware checks and the isolated major-only package. Optional upgrades remain simulation-only. Existing required-update windows retain their layouts.
