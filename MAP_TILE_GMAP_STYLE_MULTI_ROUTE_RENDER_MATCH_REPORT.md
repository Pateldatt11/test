# RouteVolt Map Tile Multi-Route UI Update

## Goal
Match the requested Google Maps-like render more closely on the actual map tile.

## Updated behavior
- Selected route is drawn as a thick blue line.
- Alternative route options are drawn as grey lines directly on the Mappls map tile.
- User can tap a grey route line on the map to select it.
- No route-selection dialog is required.
- Route time/distance labels are drawn on the map using Mappls text symbols where supported.
- A small "routes on map" legend appears on the map tile.
- Bottom sheet now shows horizontal route option cards like the render.
- Tapping a route card also selects the route, but the main selection behavior remains map-tap based.
- Start Navigation continues to use only the selected route.
- SQLite active trip/history storage still stores only the selected/used route, not unused route geometry.

## Files changed
- lib/features/map/map_screen.dart

## Files intentionally not changed
- android/
- Gradle files
- lib/services/mappls_service.dart
- lib/services/smart_map_service.dart
- lib/data/models/map_route_models.dart

## Notes
Mappls text symbols can be style-dependent. If a map style does not render a route label symbol, the route line and tap-selection behavior still work.
