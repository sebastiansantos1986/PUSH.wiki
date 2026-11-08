# Testing

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

The release passed **764 offline checks**: engine 387, Admin/package profiles 362 and JamfCheckIn 15. Universal binaries and package contents/signatures were verified. Both paused and live-mode configured installers were **built and inspected, not installed**.

## Safe checks

```bash
bash Tests/run-safe-tests.sh
bash PUSH-Admin/Tests/run-safe-tests.sh
bash JamfCheckIn/Tests/run-safe-tests.sh
```

After building the generic client, optional builder fixtures create test installers without running them:

```bash
PUSH_TEST_CLIENT="$PWD/artifacts/PUSH-Client-1.11.0.pkg" PUSH_TEST_BUILD_FOLDER="$PWD/artifacts/configured-fixtures" bash PUSH-Admin/Tests/run-safe-tests.sh
```

Choose a new fixture output folder. Ordinary Admin tests run 353 checks; full paused/full active plus major-only package fixtures bring this to 362. A separate 354-check run built the ready package with real Apple catalog data. No test installer was executed.

## Administrator pilot

Use Admin's simulated previews for buttons, logos, scheduling and recovery layouts. They never submit live requests. First install a paused configured client on an approved pilot; validate profiles, authorization, assets, login behavior and saved readiness. Only enable a live policy deliberately. A past deadline with auto-install selected can cause a real update after activation.

Native GUI, MDM profile acceptance, optional restart TCC attribution, unattended OS installation and reboot verification remain pilot work. No app/installer/profile/live request/monitor/download/update/registration/wallpaper/restart was executed during release verification.

## Popup experience release

See [Popup Experience](Popup-Experience) for customizable major-demo/notice windows, personalized banners, standalone notices, Apple hardware checks and the isolated major-only package. Optional upgrades remain simulation-only. Existing required-update windows retain their layouts.
