# Live Lock-Screen Navigation Trial

This is an experimental update for Google-Maps-style navigation notification behavior.

## Added
- Persistent live navigation notification while in-app navigation is active.
- Notification updates with next instruction, distance to instruction, remaining distance/time, and destination.
- Notification is public/ongoing/high priority so it can show on the lock screen when Android notification settings allow it.
- Notification stops when navigation stops or the map screen is disposed.

## Files changed for this trial
- `pubspec.yaml`
- `android/app/src/main/AndroidManifest.xml`
- `lib/services/navigation_notification_service.dart`
- `lib/features/map/map_screen.dart`

## Not changed
- Gradle files
- Mappls auth files
- Mappls service files
- `smart_map_service.dart`
- native Mappls plugin config

## Important limitation
This is a safe Flutter-local-notification trial, not a full Android foreground-service navigation stack. It should work while the app is alive/in RAM and navigation is active. If Android kills the app process, a full foreground service would be required for stronger Google Maps-like persistence.
