# Arrival 350 m Guard Update

Updated `lib/features/map/map_screen.dart`.

## What changed

- Added `_arrivalTriggerDistanceKm = 0.35`.
- Turn-by-turn `Arrive / Reached destination` instruction is now allowed only when:
  - straight-line distance to destination is 350 m or less, or
  - remaining route distance is 350 m or less.
- Trip destination state/completion guard now also uses the same 350 m threshold.
- The app no longer accepts final-polyline-point matching as destination arrival when the user is still far away.

## Not changed

- Mappls SDK setup
- Gradle files
- Map auth files
- Route drawing logic
- Map style/traffic layer setup
