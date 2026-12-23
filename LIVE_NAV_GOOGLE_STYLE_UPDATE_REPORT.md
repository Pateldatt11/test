# RouteVolt live navigation notification update

This update improves the Android lock-screen navigation notification so it behaves closer to a Google Maps-style navigation card while keeping the existing Mappls rendering setup intact.

## Added

- Custom Google-style live navigation notification layout.
- Premium light notification card background using the app theme palette.
- Dynamic turn arrow based on the current turn-by-turn instruction:
  - straight / continue / stay -> up arrow
  - left / slight left / sharp left -> left variants
  - right / slight right / sharp right -> right variants
  - U-turn -> U-turn arrow
  - roundabout -> roundabout arrow
  - destination reached -> check mark
- Live route progress bar in the notification.
- Live arrival text such as `Arrive 9:59 PM`.
- Live destination and remaining distance/time in expanded notification view.
- Desugaring support for `flutter_local_notifications` release builds.

## Files changed

- `pubspec.yaml` was already using `flutter_local_notifications` and `flutter_tts` from the previous live navigation update.
- `android/app/build.gradle.kts`
- `android/app/src/main/AndroidManifest.xml`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/NavigationForegroundService.kt`
- `android/app/src/main/res/layout/notification_live_navigation_collapsed.xml`
- `android/app/src/main/res/layout/notification_live_navigation_expanded.xml`
- `android/app/src/main/res/drawable/bg_live_navigation_notification.xml`
- `android/app/src/main/res/drawable/bg_navigation_arrow_bubble.xml`
- `android/app/src/main/res/drawable/nav_notification_progress.xml`
- `lib/services/navigation_notification_service.dart`
- `lib/features/map/map_screen.dart`

## Protected files not changed

- Mappls auth files
- Mappls SDK config files
- `lib/services/mappls_service.dart`
- `lib/services/smart_map_service.dart`
- Native Mappls plugin resources

## Build command

```powershell
flutter clean
flutter pub get
flutter build apk --release --build-name=2.3.5
```

On Android 13+, allow notification permission when the app asks.
