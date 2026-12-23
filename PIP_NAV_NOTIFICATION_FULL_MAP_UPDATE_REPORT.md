# PiP + Live Navigation UI Update

## What changed

- Added Android Picture-in-Picture support for live navigation sessions.
- PiP is enabled only after in-app navigation starts, and disabled when navigation stops.
- Added native Android PiP auto-enter parameters for supported Android versions.
- Reworked the in-map turn-by-turn cards to match the RouteVolt custom notification theme:
  - RV badge
  - navy/tan/champagne colors
  - dynamic turn arrow icon
  - route progress bar
  - ETA/distance/destination text
- Changed the expanded bottom-sheet `Fit` action to `Full`.
- `Full` now collapses the panel exactly like the collapse button so the map gets maximum visible space.

## What was intentionally not changed

- No Mappls SDK key setup was changed.
- No Mappls map initialization was changed.
- No route fetching or route drawing logic was changed.
- No Gradle Mappls plugin/auth handling was changed.
- The native notification XML size was not changed.

## Files updated

- `android/app/src/main/AndroidManifest.xml`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
- `lib/services/navigation_notification_service.dart`
- `lib/features/map/map_screen.dart`
