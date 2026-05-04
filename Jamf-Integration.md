# Jamf Integration

PUSH is designed to integrate tightly with Jamf Pro for fleet-wide compliance reporting. This page covers the EA setup, Smart Groups, automation scripts, and the API client you need.

## What gets created in Jamf

When you fully integrate PUSH:

1. **One Extension Attribute** — `PUSH — OS Update Compliance EA` (script-type)
2. **Three more Extension Attributes** — Days Until Deadline, Deferral Count, Deferral Reasons
3. **Five Smart Computer Groups** — for filtering compliance state across the fleet

Plus the install policy (which is just a Jamf policy that drops the .pkg, no PUSH-specific config).

## Quick path: automation scripts

The repo includes two automation scripts that handle most of the setup:

```bash
# In jamf-setup/ — creates the EA and 5 Smart Groups
./setup-jamf.sh \
    --jamf-url https://yourtenant.jamfcloud.com \
    --client-id YOUR_API_CLIENT_ID

# In jamf-ea-fix/ — updates existing EA scripts (use after edits to EA scripts)
./update-jamf-eas.sh \
    --jamf-url https://yourtenant.jamfcloud.com \
    --client-id YOUR_API_CLIENT_ID
```

Both default to dry-run mode. Add `--apply` to actually make changes. Per-object confirmation by default; add `--yes` to skip prompts.

## Jamf API client setup

You need an OAuth API client with specific privileges. Create one ONCE and reuse for all PUSH automation.

### 1. Create the API role

Jamf Pro → Settings → User accounts and groups → API Roles → New

**Name:** `PUSH Setup` (or whatever you prefer)

**Privileges (the minimum):**
- ✅ Read Computer Extension Attributes
- ✅ Create Computer Extension Attributes
- ✅ Update Computer Extension Attributes
- ✅ Read Smart Computer Groups
- ✅ Create Smart Computer Groups
- ✅ Update Smart Computer Groups
- ✅ Read Computers

Save.

### 2. Create the API client

Jamf Pro → Settings → User accounts and groups → API Integrations → New

- **Display name:** `PUSH Setup Client`
- **Authorization scope:** Assign the `PUSH Setup` role you just created
- **Access token lifetime:** default is fine

Save. Copy the **Client ID** and **Client Secret** — the secret won't be shown again.

### 3. Test authentication

```bash
curl -s -X POST "https://yourtenant.jamfcloud.com/api/oauth/token" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    --data-urlencode "client_id=YOUR_CLIENT_ID" \
    --data-urlencode "grant_type=client_credentials" \
    --data-urlencode "client_secret=YOUR_SECRET"
```

Should return `{"access_token": "...", "token_type": "Bearer", ...}`. If you see `{"error": "invalid_client"}`, double-check the Client ID and Secret.

## Extension Attributes

PUSH uses four EAs. All are script-type — Jamf runs them on each Mac during inventory recon.

### `PUSH — OS Update Compliance EA`

Returns one of:
- `Compliant`
- `Non-Compliant | Running: 15.7.4 | Target: 26.4.1 | Deferrals: 0/7`
- `Past Deadline | Running: 15.7.4 | Target: 26.4.1`
- `Install Started | Running: 15.7.4 → 26.4.1`
- `Not configured`
- `PUSH not installed`

Source: `jamf-setup/push-os-compliance.sh` and `jamf-ea-fix/eas/ea-os-update-compliance.sh`

### `PUSH — Days Until Deadline EA`

Integer. Returns:
- `N` = N days until deadline
- `0` = deadline today
- `-N` = N days past deadline
- `-1` = no deadline configured

Source: `jamf-ea-fix/eas/ea-days-until-deadline.sh`

### `PUSH — Deferral Count EA`

Integer. Returns the number of times the user has clicked "Later" in the current cycle. Resets on successful upgrade or `push-cli reset`.

Source: `jamf-ea-fix/eas/ea-deferral-count.sh`

### `PUSH — Deferral Reasons EA`

Comma-separated list of reasons (or "None"). Only populated if `ui.requireDeferralReason: true`.

Source: `jamf-ea-fix/eas/ea-deferral-reasons.sh`

## Smart Computer Groups

The setup script creates five groups. Use these in policies and dashboards.

### PUSH: Compliant
**Filter:** `OS Update Compliance EA` is `Compliant`

Goal state. Most Macs should be here most of the time.

### PUSH: Non-Compliant - Active
**Filter:** EA contains `Non-Compliant` AND NOT `Past Deadline`

Macs in the soft-pressure phase — within deadline window, getting nudges. Watch this group's deferral patterns.

### PUSH: Past Deadline
**Filter:** EA contains `Past Deadline`

Most actionable group. If a Mac sits here longer than 24-48h, something's blocking forced install — investigate.

### PUSH: Install In Progress
**Filter:** EA contains `Install Started`

Snapshot in time. Healthy install: 30-60 minutes here, then the Mac moves to Compliant. Stuck install: hours here, with no progress.

### PUSH: Not Reporting
**Filter:** EA is `Not Installed` OR is blank

Macs that don't have PUSH yet, OR haven't run inventory recently. Use this for tracking deployment progress.

## Why the script-type EA

You might wonder why PUSH uses script-type EAs instead of pushing values to Jamf directly via API.

**Pros of script-type EAs:**
- Single source of truth — Jamf runs the script, gets the answer fresh
- No API auth needed at runtime
- Survives Jamf API outages (script keeps running on next inventory)
- Easy for other IT staff to understand and modify
- Standard Jamf admin pattern

**Cons:**
- Updates only on inventory recon (not real-time)
- Must update the EA script in Jamf when format changes — that's what `update-jamf-eas.sh` is for

PUSH's `auto-check` triggers `jamf recon` after every successful run, so EAs update reasonably quickly (within minutes of a state change).

## Optional: PUSH's own API push

PUSH can ALSO push EA values directly via API instead of relying on the script-type EA. This is the OLD path and currently disabled by default in v1.1.

To enable:
```bash
sudo push-cli config set jamf.reportEAAfterCheck true
sudo push-cli config set jamf.url "https://yourtenant.jamfcloud.com"
```

In v1.1 this just triggers `jamf recon` (which causes Jamf to re-collect via the script EA). It doesn't push the value directly.

## Install policy setup

Once the EAs and Smart Groups exist, set up the install policy:

1. **Computers → Policies → New**

2. **General:**
   - Display name: `PUSH — Install`
   - Trigger: `Recurring Check-in` or a custom trigger (or both)
   - Frequency: `Once per computer` for initial deployment

3. **Packages:**
   - Add `PUSH-1.1.0.pkg`

4. **Files and Processes:**
   - Optional post-install script (sets `update.targetVersion`, `jamf.url`, etc.)

5. **Scope:**
   - Initial pilot: scope to a **Static Group** of 3 specific Macs
   - Production rollout: scope to a Smart Group like "All Managed Macs" minus exclusions

6. Save and enable.

## Operational dashboards

Jamf Pro doesn't have built-in compliance counters as widgets, but you can:

- **Membership counts:** click into each Smart Group, the count shows on the page. Manual but works.
- **Splunk / Datadog dashboard:** poll Jamf Classic API for Smart Group memberships, render as graphs.
- **Email reports:** schedule a Jamf Self Service or external script to send weekly EA summaries.
- **PUSH's own report command:** `sudo push-cli report` generates an HTML report. Could be uploaded to a shared web location for non-Jamf-admin viewers.

## Updating EAs when their scripts change

When you update one of the EA scripts (e.g., to fix a bug or add a new state), use the update script:

```bash
cd jamf-ea-fix
./update-jamf-eas.sh \
    --jamf-url https://yourtenant.jamfcloud.com \
    --client-id YOUR_CLIENT_ID \
    --apply
```

This:
- Looks up each EA by name in Jamf
- Compares current script body to local file
- Backs up current script to `ea-backups/<ea-name>.backup-<timestamp>.sh`
- Updates if changed, with per-EA confirmation
- Verifies by re-reading after each update

If something goes wrong, the backup files are paste-ready into the Jamf web UI.

## Removing PUSH from Jamf

If you want to fully decommission PUSH (e.g., switching to a different update tool):

1. **Disable the install policy** — stop new deployments
2. **Run an uninstall policy** — runs `push-uninstall.sh` on every Mac
3. **Delete the EAs** — Settings → Extension Attributes → delete each of the four PUSH EAs
4. **Delete the Smart Groups** — Computers → Smart Computer Groups → delete each PUSH group
5. **Delete the install policy** — Computers → Policies → delete

The API client and role can stay if you're using them for other PUSH-adjacent automation.
