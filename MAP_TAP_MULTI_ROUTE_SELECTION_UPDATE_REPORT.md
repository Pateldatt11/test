# RouteVolt Map Tap Multi-Route Selection Update

## Base used

`smart_multi_energy_route_finder_feedback_routevolt_theme_editor_fixed.zip` / source-truth based RouteVolt project.

## Goal

Remove any Google Maps-style route-selection dialog concept and let users select alternative routes directly on the map:

- selected route = thick blue line
- alternative routes = grey thin lines
- user taps a grey route line = it becomes selected
- no route-selection dialog is opened
- Start Navigation uses the selected route
- SQLite stores only the selected/used route as full route data

## Files changed

- `lib/features/map/map_screen.dart`
- `lib/app.dart`

## Map behavior added

- Draws available alternative route candidates on the Mappls map before navigation starts.
- Draws unused alternatives as grey route lines.
- Draws selected route as the existing bright blue route line.
- Handles `onMapClick` and checks whether the tap is near a grey alternative route.
- Applies the nearest tapped alternative route using `RouteResultModel.applyRouteCandidate()`.
- Updates `_route` so the map line, ETA, distance, timeline and Start Navigation all use the selected route.
- Saves only active selected route state with `saveActiveTrip()`; does not create new history rows during selection.

## Storage safety

The existing selected-route-only storage logic remains active. Unused route geometry is not persisted into SQLite history. Only the selected route's main `routePoints`, `routeSteps`, stops, timeline, and selected route metadata are persisted.

## Compile fix included

`lib/app.dart` was also fixed by removing the const map with `Locale` keys, resolving:

`const_map_key_not_primitive_equality`

## Locked files not changed

- `android/`
- Gradle files
- `lib/services/mappls_service.dart`
- `lib/services/smart_map_service.dart`
- `lib/data/models/map_route_models.dart`

## Test commands

```bash
flutter clean
flutter pub get
flutter analyze
flutter build apk --debug
```
