# RouteVolt Live Navigation Notification Bug Fix

## Fixed issue
When navigation started, the app could fall back to the standard Android notification layout. That happened because the Dart service still had a default `flutter_local_notifications` fallback path when the native foreground service was not used.

## What changed
- The live navigation notification now uses the native custom foreground notification layout only.
- Removed the default Android notification fallback during active navigation updates.
- Kept the custom white rounded navigation card background.
- Replaced text arrows with real vector arrow icons.
- Added dynamic arrow resources for straight, left, right, slight turns, sharp turns, U-turn, roundabout, and destination reached.
- Added clickable `Exit navigation` text inside the custom notification layout.
- Kept the notification progress bar and live route details.

## Protected areas not changed in this fix
- Gradle files were not changed in this fix.
- Mappls auth files were not changed.
- Mappls service files were not changed.
- Map rendering SDK/plugin config was not changed.
- `lib/features/map/map_screen.dart` was not changed in this fix.
