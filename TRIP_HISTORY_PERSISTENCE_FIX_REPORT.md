# Trip History Persistence Fix

## Fixed
- Completed trips no longer hide older saved/planned trips in Home or Trip Manager.
- Trip history retrieval now merges completed trips and older saved route history instead of returning only completed rows.
- Immediate duplicate rows are still suppressed only inside a short guard window.
- Deleting one completed trip no longer makes unrelated old trips disappear from the displayed list.
- Route Details distance formatting still keeps short routes like 0.4 km instead of 0 km.

## Files changed
- `lib/data/local/routevolt_local_database.dart`
- `lib/features/route_details/route_details_screen.dart`

## Not changed
- Gradle files
- Mappls SDK/auth/config files
- Native Android notification/PiP files
- Route drawing / Mappls API setup
