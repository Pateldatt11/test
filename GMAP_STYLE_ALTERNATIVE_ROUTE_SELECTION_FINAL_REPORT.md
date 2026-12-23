# RouteVolt Google Maps-Style Alternative Route Selection Final Update

## Goal
Make RouteVolt multi-route behavior match Google Maps route selection:

- selected route appears as a thick blue line on the map
- alternative routes appear as grey lines on the map
- user taps a grey route line directly to select it
- tapped route becomes blue immediately
- previously selected route becomes grey
- no separate route selection dialog is needed
- Start/In-app navigation uses only the selected blue route
- SQLite continues to persist only the selected/used route, not unused alternative route geometry

## Updated file

- `lib/features/map/map_screen.dart`

## Map behavior

- Alternative routes are drawn first as grey lines behind the selected route.
- Selected route is drawn on top as a bright Google Maps-style blue route.
- Route labels show time + distance for both selected and alternative routes.
- Tap hit detection is larger than the visible route line so normal thumb taps can select alternatives.
- Route selection updates active trip only; it does not create extra trip-history rows.

## Bottom sheet behavior

- Removed the heavy route-option strip from the collapsed route preview.
- Bottom sheet now shows the selected route summary only.
- User guidance says to tap a grey route on the map to switch routes.

## Files intentionally not touched

- `android/`
- Gradle files
- `lib/services/mappls_service.dart`
- `lib/services/smart_map_service.dart`
- `lib/data/models/map_route_models.dart`

## Storage rule preserved

Only the selected route is stored for trip history / completed trip persistence. Unused route options remain temporary UI choices while the user is on the route preview screen.
