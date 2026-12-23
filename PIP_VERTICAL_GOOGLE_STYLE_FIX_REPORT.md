# PiP Vertical Google-Style Fix

Updated the live navigation PiP behavior without changing Mappls SDK keys, Gradle plugins, route APIs, or Mappls map configuration.

## Changed files

- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
  - Previous vertical PiP ratio was replaced with square `1:1` by the latest update.
  - Keeps Android 12+ auto-enter PiP enabled for active navigation.
  - Sends PiP enter/exit state back to Flutter.

- `lib/services/navigation_notification_service.dart`
  - Added a PiP state stream from native Android to Flutter.
  - Keeps notification and PiP state synchronized with live navigation.

- `lib/features/map/map_screen.dart`
  - Added a dedicated compact PiP navigation surface.
  - PiP now shows Google Maps-style information: destination, remaining distance, ETA, energy type, live/preview state, next turn, next-turn distance, route progress, and stop summary.
  - The normal full map screen size and full/collapse panel remain unchanged.

## Not changed

- No Gradle plugin changes.
- No Mappls API key/auth asset changes.
- No Mappls route drawing logic changes.
- No native map configuration changes.
