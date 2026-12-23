# RouteVolt live navigation notification dismiss fix

## Bug fixed
When the user was inside the app and removed/dismissed the live navigation notification, route updates could recreate the notification immediately.

## New behavior
- App foreground / user inside Map screen: notification stays hidden, because the in-app navigation screen is already visible.
- App background / lock screen: the custom live navigation notification appears with live route details.
- User taps Exit navigation in the notification: native notification is suppressed and does not come back on the next route update until a new navigation session starts.
- New navigation session: suppression resets automatically.

## Files changed
- `lib/services/navigation_notification_service.dart`
- `lib/features/map/map_screen.dart`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/NavigationForegroundService.kt`

## Protected files not changed
- Gradle files
- Mappls auth files
- Mappls service files
- Smart map service files
- Mappls plugin/native config
