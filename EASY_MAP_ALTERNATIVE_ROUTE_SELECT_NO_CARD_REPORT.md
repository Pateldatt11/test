# RouteVolt Map Alternative Route Selection Cleanup

Base package: routevolt_google_maps_style_alternative_routes_with_cache.zip

## Updated behavior

- Removed the large selected-route detail card from the map bottom sheet.
- Kept the Google Maps-style route selection directly on the map.
- Selected route remains blue.
- Alternative routes remain grey.
- User taps a grey route on the map to select it.
- A short floating snackbar confirms the selected route.
- Bottom sheet is now shorter and gives more map visibility.
- Alternative route lines are drawn thicker so they are easier to visually target.
- Tap hit-zone tolerance is increased for long routes, so users do not need to zoom in deeply before selecting an alternative route.

## Storage behavior

- Active trip updates when route changes.
- Trip history does not create extra rows on route selection.
- SQLite still stores only the selected/used route for navigation/history.

## Files changed

- lib/features/map/map_screen.dart

## Files not touched

- android/
- Gradle files
- lib/services/mappls_service.dart
- lib/services/smart_map_service.dart
- lib/data/models/map_route_models.dart
