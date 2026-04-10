# Jamf Integration

PUSH is designed to work alongside Jamf Pro. It reports compliance status via Extension Attributes and runs `jamf recon` automatically after upgrades complete.

---

## Extension Attribute

Create a Script EA in Jamf Pro to report compliance:

**Jamf Pro → Computers → Extension Attributes → New**

- **Name:** OS Update Compliance
- **Data Type:** String
- **Input Type:** Script

```bash
#!/bin/bash
result=$(/Library/Management/PUSH/push-cli check 2>/dev/null)
echo "<result>$result</result>"
```

PUSH also writes this EA automatically after every `auto-check` run if `jamf.url` and `jamf.eaName` are configured in `config.yaml`.

---

## Smart Groups

Create smart groups based on the EA to track fleet compliance:

### Non-Compliant Macs
- **Criteria:** `OS Update Compliance` — `contains` — `non-compliant`

### Compliant Macs
- **Criteria:** `OS Update Compliance` — `contains` — `compliant`

### Deferrals Exhausted
- **Criteria:** `OS Update Compliance` — `contains` — `3/3`

---

## Post-Install Script

Use a Jamf post-install script to customize PUSH after deployment. Pass sensitive values as Jamf script parameters.

```bash
#!/bin/bash
# PUSH Post-Install Configuration Script
# Parameters:
#   $4 = Local admin account name
#   $5 = Local admin password
#   $6 = Target macOS version (optional override)
#   $7 = Jamf Pro URL

ADMIN_ACCOUNT="${4:-localadmin}"
ADMIN_PASSWORD="$5"
JAMF_URL="${7:-}"

CLI="/Library/Management/PUSH/push-cli"

# Wait for PUSH to be installed
sleep 5

# Configure Jamf URL if provided
if [[ -n "$JAMF_URL" ]]; then
    "$CLI" config set jamf.url "$JAMF_URL"
fi

# Configure alert window for your org
sudo "$CLI" config set schedule.alertStartHour 8
sudo "$CLI" config set schedule.alertEndHour 18
sudo "$CLI" config set schedule.skipWeekends true

# Store local admin password in System Keychain
if [[ -n "$ADMIN_ACCOUNT" && -n "$ADMIN_PASSWORD" ]]; then
    sudo "$CLI" auth set-password --account "$ADMIN_ACCOUNT" <<< "$ADMIN_PASSWORD"
fi

# Run first check immediately
sudo "$CLI" auto-check

exit 0
```

---

## Configure Jamf Reporting

Add your Jamf Pro URL and credentials to `config.yaml` to enable automatic EA reporting:

```bash
sudo push-cli config set jamf.url "https://yourorg.jamfcloud.com"
sudo push-cli config set jamf.eaName "OS Update Compliance"

# OAuth (recommended for Jamf Pro 10.48+)
sudo push-cli config set jamf.clientId "your-client-id"
sudo push-cli config set jamf.clientSecret "your-client-secret"
```

PUSH will then:
- Update the EA after every `auto-check` run
- Run `jamf recon` automatically after a successful upgrade

---

## Webhook Notifications

PUSH can POST compliance data to a webhook URL when updates are detected:

```bash
sudo push-cli config set auto.adminWebhookURL "https://hooks.slack.com/services/..."
sudo push-cli config set auto.notifyAdminOnDetection true
```

The webhook payload:
```json
{
  "version": "26.4.1",
  "releaseType": "major",
  "deadline": "2026-05-09T18:00:00Z",
  "machine": "MacBook-Pro-123",
  "serialNumber": "ABC123XYZ"
}
```

---

## Recommended Jamf Policy Setup

| Policy | Trigger | Scope | Frequency |
|--------|---------|-------|-----------|
| Deploy PUSH | Enrollment Complete | All Macs | Once per computer |
| Update PUSH | Recurring Check-in | All Macs | Once per day |
| Force Update (deadline) | Recurring Check-in | Non-Compliant Smart Group | Once per day |
