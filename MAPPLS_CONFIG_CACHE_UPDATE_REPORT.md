# Mappls Config + Token-Saving Cache Update

## Mappls config files

The uploaded Mappls Android config files were copied into both supported locations:

- `android/app/app1779776810404i2056454262.a.conf`
- `android/app/app1779776810404i2056454262.a.olf`
- `android/app/src/main/assets/app1779776810404i2056454262.a.conf`
- `android/app/src/main/assets/app1779776810404i2056454262.a.olf`

This keeps the native Android Mappls SDK able to load the map from the provided config files inside the APK.

## Native Map rendering

Updated `lib/features/map/map_screen.dart`:

- The navigation screen still uses the real `MapplsMap` widget.
- Removed the generated `reference_map_route.png` fake map image from the live navigation map fallback.
- The fallback is now only a neutral loading/status canvas, so the visible live map must come from the Mappls SDK/config files.
- Fixed a duplicated `lineColor` argument that could break analysis/build.

## API/token-saving cache

Added:

- `lib/services/mappls_api_cache_service.dart`

Updated:

- `lib/services/mappls_service.dart`
- `lib/data/models/map_route_models.dart`

Persistent cache now stores Mappls REST results in `SharedPreferences`:

- Place/geocode cache: 7 days
- Route cache: 14 days
- Station lookup cache: 12 hours

Route cache keys use approximately 100 m GPS buckets. This prevents tiny GPS drift from creating a new API route call every time the user starts navigation near the same start point.

## Important note

This cache stores route/place/station API data. It does not illegally cache Mappls map tiles or replace the native SDK renderer. The visible map still needs the Mappls SDK config files, valid package name/SHA mapping, and network access for live tiles.
