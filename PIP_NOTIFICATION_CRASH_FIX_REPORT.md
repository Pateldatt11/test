# PiP notification duplicate/crash stabilization

## What was fixed

1. PiP is now treated as a visible navigation surface. While the user is in PiP, RouteVolt keeps the lock-screen foreground notification hidden instead of recreating it on every GPS or turn update.

2. Native PiP transition now notifies Flutter immediately from `onUserLeaveHint()` and from manual PiP entry. This closes the race where Android sends `inactive/paused` before `onPictureInPictureModeChanged()`, which previously caused a duplicate notification to start while the PiP window was opening.

3. Foreground-service crash guard was added. If the notification is hidden/suppressed, `MainActivity` no longer calls `startForegroundService()` for normal updates. This avoids the Android crash path where a service is started as a foreground service but then suppresses itself before `startForeground()` is called.

4. Notification updates are now throttled and de-duplicated. Repeated route/location updates within PiP or foreground mode no longer spam the native foreground service.

5. User-dismissed notification behavior stays fixed. If the user removes the live notification, regular updates do not recreate it. A fresh navigation start still resets suppression correctly.

## Files changed

- `lib/services/navigation_notification_service.dart`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/NavigationForegroundService.kt`

## Map safety

No Mappls SDK keys, Gradle plugins, Mappls map widget setup, route drawing logic, camera drawing logic, or map API calls were changed.
