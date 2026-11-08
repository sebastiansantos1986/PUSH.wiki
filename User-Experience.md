# User Experience

Developer: Sebastian Santos. Current engine 1.6.0 / Admin 0.5.0.

## Toast and full prompt

The compact toast is a reminder between full prompts. Its Later button and close button do not request an installation or consume a macOS deferral. A live toast's Install choice can request the real installation workflow.

The full macOS prompt shows the current/required versions, deadline, deferral information and available actions. Explicit Later can count toward the macOS deferral budget. Schedule opens a reminder date picker; this schedules a **reminder**, not an unconditional unattended installation appointment. Deadline and live-policy restrictions still apply.

A configured hard block or install-after-deadline policy can escalate behavior. Timing alone does not bypass managed authorization or installation preflight.

## Preview versus live prompt

| How it is opened | Behavior |
| --- | --- |
| PUSH Admin Popup Studio | Simulated button actions and sample state |
| `push-cli popup <state>` | Manual UI test; reports the selected action without invoking an upgrade |
| `apps preview` / `entra preview` | Simulated module preview |
| Scheduled checks / live notify commands | Real policy; Install or Update choices can invoke real actions |
| Live Entra Register Now | Opens the configured Self Service policy; does not prove registration completed |

A preview may show the currently configured target even when the Mac is already compliant. That is a layout test, not a new update assessment.

## Button responses

The CLI waits for the displayed popup's response. Install, Later, close, reminder scheduling and timeout are distinguished. A launch failure is not a user choice. Toast timeout is distinct from a scheduling response.

In manual tests, clicking Install only reports the preview choice. In a live workflow, selecting an installation action can start a real update. For safe evaluation, use [Testing](Testing) rather than `auto-check --force`.

## Appearance and branding

Set organization details, messages, accent color and logo using Admin. Choose a preview image directly in Popup Studio and check it in the popup preview. `ui.logoPath` references a deployed asset; `ui.sfSymbolName` can select a symbol.

`ui.popupBackgroundStyle` supports `solid` or `frosted`, with `ui.popupOpacityPercent` for appearance. Preview solid and frosted styles on the actual test Mac; macOS accessibility and appearance settings can affect translucency. Review every button in Studio and with a standalone preview before enabling live monitoring.

## Restart prompts

Uptime policy and an OS installation restart are separate contexts. Use `popup rebootNudge` or `popup rebootForce` for simulated layout/button testing. Live `reboot` actions can restart the Mac and belong in a planned operational test, not a visual-only test.

The current policy disables password-capture prompts. Missing managed authorization is reported for IT. It does not ask an end user to supply a login password as an installation fallback.

Historical screenshots remain in the wiki repository. They are not evidence of the current layout or validation of current button behavior.

## Current additions

[Deadline Recovery](Deadline-Recovery) explains failed post-deadline attempts with persistent guarded countdowns. [JamfCheckIn](JamfCheckIn) is the only employee menu app; there is no second PUSH menu. [Wallpaper and History](Wallpaper-and-History) separates actual delivery evidence from attempted launches. Fresh policy does not restrict reminders to working hours unless `schedule.respectAlertWindow` is enabled.

## Popup experience release

See [Popup Experience](Popup-Experience) for customizable major-demo/notice windows, personalized banners, standalone notices, Apple hardware checks and the isolated major-only package. Optional upgrades remain simulation-only. Existing required-update windows retain their layouts.
