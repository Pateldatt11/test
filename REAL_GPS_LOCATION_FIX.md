# Real GPS location fix

This build removes automatic dummy/default start-location fallback for live route planning and navigation.

## Changed behavior

- Route Finder starts in `Live GPS` mode by default.
- If device Location/GPS is off, the app shows a popup with `Open settings` / `Turn on GPS`.
- If location permission is denied or permanently denied, the app shows a permission popup and opens app settings.
- Live route calculation uses the real device GPS coordinate as origin.
- RouteService no longer falls back to Ahmedabad coordinates when GPS is missing.
- Map navigation no longer simulates movement when GPS is unavailable.
- Map navigation starts only after accurate GPS is available.
- Station Finder no longer searches from the default city when GPS is unavailable.

## Files updated

- `lib/services/location_service.dart`
- `lib/services/route_service.dart`
- `lib/features/route_finder/route_finder_screen.dart`
- `lib/features/map/map_screen.dart`
- `lib/features/station_finder/station_finder_screen.dart`

## Build commands

```powershell
flutter clean
Remove-Item -Recurse -Force build -ErrorAction SilentlyContinue
flutter pub get
flutter build apk --release
```

## Map UI and token-saving update

- Added a Google Maps-style control stack: traffic, map mode switch, recenter, and reload route.
- Added `Lite map` mode as the default map renderer.
- Lite map uses raster OpenStreetMap tiles for visual display, while Mappls REST still handles search, route, and station data.
- Added a one-tap switch to `Mappls vector map` for native SDK view.
- This reduces Mappls vector tile/session/token usage because the vector SDK is loaded only when the user switches to it.
- The app does not clone Google Maps branding or copyrighted UI exactly; it uses a similar navigation UX pattern with original styling.
