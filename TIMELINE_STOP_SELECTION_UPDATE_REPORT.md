# Timeline Stop Selection Update

This update adds manual/automatic station stop selection without changing the route, Mappls SDK, or navigation flow.

## Added

- Stop selection mode on route result:
  - Automatic best stop
  - Select myself
- Station finder now sorts compatible stations from nearest to farthest.
- Usable station cards now include a direct `Use this stop` action.
- Manually selected station is saved into the route timeline and local route cache.
- Route details now includes `Edit Route Timeline` actions:
  - Auto stop
  - Select myself
  - Skip stop
- If the user skips the auto-generated stop, the timeline and live navigation stop list respect that skip.
- Map screen / Google Maps handoff now respects the user-selected or skipped timeline stop.
- Find Best Route button now has an animated glowing/progress treatment while API route optimization is running.

## Files changed

- `lib/data/models/route_result_model.dart`
- `lib/data/local/routevolt_local_database.dart`
- `lib/features/route_finder/route_finder_screen.dart`
- `lib/features/result/route_result_screen.dart`
- `lib/features/route_details/route_details_screen.dart`
- `lib/features/station_finder/station_finder_screen.dart`
- `lib/features/station_details/station_details_screen.dart`
- `lib/features/map/map_screen.dart`
- `lib/features/result/navigation_ready_screen.dart`

## Notes

- Mappls config file placement from the previous ZIP is preserved.
- Native Mappls map rendering remains unchanged.
- Route/station API services are not replaced.
- Run `flutter clean`, `flutter pub get`, and `flutter analyze` after extracting.
