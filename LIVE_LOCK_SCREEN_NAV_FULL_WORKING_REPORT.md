# RouteVolt live lock-screen navigation notification update

This update converts the previous local-notification trial into a stronger Android foreground navigation notification.

## Added

- Native Android foreground service for navigation notification.
- Flutter ↔ Android MethodChannel bridge.
- Persistent lock-screen notification while navigation is active.
- Live notification updates for next instruction, next distance, remaining distance/time, and destination.
- Local notification fallback if Android blocks foreground service startup.
- Notification stops when user stops navigation or exits the map screen.

## Files changed

- `pubspec.yaml`
- `android/app/src/main/AndroidManifest.xml`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/NavigationForegroundService.kt`
- `lib/services/navigation_notification_service.dart`
- `lib/features/map/map_screen.dart`

## Files intentionally not changed

- Gradle files
- Mappls auth `.a.conf` / `.a.olf` assets
- Mappls plugin/native SDK config
- `lib/services/mappls_service.dart`
- `lib/services/smart_map_service.dart`

## Notes

- Android 13+ requires notification permission from the user.
- Real live navigation uses the native foreground service when GPS navigation is active.
- Preview/simulated navigation uses the local fallback notification to avoid foreground-service permission conflicts when location permission is denied.
- This does not change Mappls rendering/auth setup.
