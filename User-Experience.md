# User Experience

PUSH communicates with users through a series of escalating UI states. All popups respect the configured alert window (default 8am–6pm weekdays) and meeting detection.

---

## Soft Nudge

The soft nudge appears once per day. Users can defer up to the configured maximum (default 3 times). Each deferral is recorded and reported to Jamf.

![Soft Nudge](screenshots/softnudge.png)

- Shows current vs required macOS version
- Displays days remaining until deadline and deferrals left
- **Remind Me Later** — costs one deferral, nudge returns tomorrow
- **Begin Upgrade** — starts the install workflow immediately

```bash
sudo push-cli popup softNudge
```

---

## Hard Block

Appears when the deadline has passed or all deferrals are exhausted. The user cannot dismiss this popup — they must install.

![Hard Block](screenshots/hardblock.png)

- Red urgent header
- No deferral option
- Full-screen frost overlay mode available via `hardBlockFullscreen: true`

```bash
sudo push-cli popup hardBlock
```

---

## Toast Notification

A lightweight corner notification that appears every hour between nudges. Non-blocking — users can dismiss it or act on it.

![Toast](screenshots/toast.png)

- Personalized greeting using the logged-in user's name
- Countdown timer (pauses on hover)
- **Later** — dismisses without counting a deferral
- **Install Now** — starts the install workflow

```bash
sudo push-cli popup toast
```

---

## Password Prompt

Appears on Apple Silicon Macs when no password is stored in the System Keychain. Required for `startosinstall` to authenticate.

![Password Prompt](screenshots/password.png)

> **Tip:** Store the password in advance using `push-cli auth set-password` to skip this prompt entirely.

```bash
sudo push-cli popup passwordPrompt
```

---

## Downloading — Connecting

Shown immediately when the download begins, before the first bytes arrive.

![Downloading 0%](screenshots/downloading-0.png)

```bash
sudo push-cli popup downloading --download-progress 0.0 --download-subtitle "Connecting to Apple servers…"
```

---

## Downloading — In Progress

Real-time download progress tracked via disk usage of the installer file.

![Downloading 42%](screenshots/downloading-42.png)

```bash
sudo push-cli popup downloading --download-progress 0.42 --download-subtitle "Downloading macOS… 42.0%"
```

---

## Downloading — Finalizing

When the file size exceeds the initial estimate, the subtitle switches to GB-based tracking.

![Downloading 96%](screenshots/downloading-96.png)

```bash
sudo push-cli popup downloading --download-progress 0.96 --download-subtitle "Finalizing download… 11 of 13 GB"
```

---

## Installing

Shown while `startosinstall` is preparing the upgrade. Progress is time-based (0→92% over 15 minutes) with a live countdown.

![Installing](screenshots/installing.png)

- Progress bar animates smoothly over the expected install time
- Subtitle counts down minutes until restart
- Machine reboots automatically when startosinstall finishes

```bash
sudo push-cli popup installing
```

---

## Restart Required

Appears for minor updates that require a quick restart (native pending update path).

![Rebooting](screenshots/rebooting.png)

- 60-second countdown
- **Restart Now** — triggers restart immediately
- Auto-restarts when countdown reaches zero

```bash
sudo push-cli popup rebooting
```

---

## Already Compliant

Shown when the machine is already running the required version.

![Compliant](screenshots/compliant.png)

```bash
sudo push-cli popup compliant
```

---

## Error

Shown when something goes wrong during download or install. Includes the specific error message and IT contact info if configured.

![Error](screenshots/error.png)

```bash
sudo push-cli popup error --error "Could not download the macOS installer. Please contact IT support."
```

---

## Disk Space Insufficient

Shown when the Mac doesn't have enough free space to install the upgrade (default minimum: 40 GB).

![Disk Space](screenshots/diskspace.png)

- Shows available vs required storage with a visual gauge
- Actionable tips to free up space
- **Open Storage Settings** — opens macOS Storage management
- **Contact IT** — dismisses and lets IT know

```bash
sudo push-cli popup preflightDisk --disk-available 8.5 --disk-required 40
```
