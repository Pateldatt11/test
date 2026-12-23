# Arrival Near / 100 m Completion Fix

Updated the Map Screen arrival handling to avoid showing the trip completion sheet while the user is still far from the destination.

## Behavior

- More than 350 m remaining: normal turn-by-turn instruction.
- 350 m or less remaining: show `Arrival is near` only.
- 100 m or less remaining: show `Arrived at destination` and allow trip completion.
- Preview/simulation mode no longer completes only because the simulated marker reaches the final Mappls polyline point.

## Changed file

- `lib/features/map/map_screen.dart`

## Not changed

- Gradle files
- Mappls SDK/auth/config
- Routing API setup
- Route drawing logic
