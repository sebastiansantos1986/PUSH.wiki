# Wallpaper and delivery history

Developer: Sebastian Santos · Engine 1.11.0 / Admin 1.3.0 / JamfCheckIn 1.1.1.

Both features are available in PUSH Admin; wallpaper is opt-in.

## Compliance wallpaper

Choose a custom non-compliant image in Admin or use the included default. Images are normalized/staged, shown in previews and included in deployment exports/configured installers. The original image and current desktop are not changed just by selection.

During eligible live checks below target, PUSH compares/reasserts the managed background. User-session native desktop APIs apply it, with a per-display baseline. On compliance, it restores the personal baseline when still using the PUSH image, while preserving a newer user choice. Validate inactive Spaces and display changes on a pilot.

Use [Configuration](Configuration) for `compliance.wallpaperEnabled`, `nonCompliantWallpaper` and `compliantWallpaper`. Existing imported custom paths must have their image staged again before export; missing assets stop the export rather than silently disappearing.

## Delivery history

Saved events distinguish attempts, displayed windows, button responses, close/timeout, delayed/failed delivery and completed operations. Preview/manual/scheduled sources remain distinct. Asynchronous launch is not invented proof of visibility, and automatic expiry is not user consent.

History is local and bounded. Refresh reads saved evidence; it does not send a toast, start an update or change wallpaper. No new screenshot or GUI behavior is claimed from offline fixtures.
