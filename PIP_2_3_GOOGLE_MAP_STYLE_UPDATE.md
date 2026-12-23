# PiP 2:3 Google Maps Style Update

Updated RouteVolt PiP to use a 2:3 vertical aspect ratio hint.

Changed files:
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
- `lib/services/navigation_notification_service.dart`

What changed:
- Default PiP aspect ratio changed from `16:10` to `2:3`.
- PiP source rectangle now uses the full app surface so Android can transition/crop around the full map-visible PiP UI.
- Mappls SDK, map initialization, route drawing, Mappls keys/config, and Gradle Mappls setup were not changed.

Note: Android launchers can still clamp PiP dimensions, but the app now sends the 2:3 profile through native `PictureInPictureParams`.
