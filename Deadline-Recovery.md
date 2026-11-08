# Deadline failure recovery

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

After a failed post-deadline installation, PUSH saves a sanitized reason. The next eligible worker check can show the recovery notice with **Update now** and, for eligible temporary failures, a countdown.

Defaults: first countdown **10 minutes**, minimum spacing after an automatic attempt **30 minutes**, at most **3 automatic retries per rolling 24 hours**. Closing the window does not reset its absolute saved retry time. If closed, a later eligible worker cycle handles expiry. A displayed notice is required before automatic retry.

The worker re-reads live policy and rechecks target, authorization, competing installers, pending reboot, DDM, meetings, disk and power. Missing credentials/authorization, invalid signatures/version evidence and damaged state require IT; no false countdown bypass is provided. Repeated failures back off and stop at the automatic budget. Explicit retries retain preflight.

Staging an installer is not a verified OS upgrade. A confirmed restart that misses the intended target returns to recovery. Saved state is not cleared blindly to make a force command run.

```yaml
update:
  deadlineRecoveryEnabled: true
  retryCountdownMinutes: 10
  retryBackoffMinutes: 30
  maxAutomaticRetriesPerDay: 3
  allowUserUpdateRequests: true
ui:
  menuBarEnabled: true
```

Automatic retry also requires live enabled policy, a passed deadline and selected automatic installation. The explicit YAML deadline override remains authoritative. Preview recovery safely in Admin; do not create a real failed update to test the UI.
