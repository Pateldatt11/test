# Navigation Map Update Report

## What changed

- Reworked the navigation screen so the **Mappls SDK map is always the main full-screen map layer**.
- Removed the static generated map image as the main map base from `map_screen.dart`.
- Added a **collapsible navigation panel** so users can see the full map while navigating.
- Added two navigation choices:
  - **In-app**: starts the existing Mappls-based navigation flow.
  - **Google Maps**: opens Google Maps with the same route timeline using station stops as waypoints.
- Added station waypoint support for recharge/refuel stops:
  - `Start -> Recharge/Refuel Station -> Destination`
- Kept the existing route flow, models, services, Mappls SDK integration, and app navigation unchanged.

## Updated file

- `lib/features/map/map_screen.dart`

## Notes

The Google Maps button builds this route format:

```text
https://www.google.com/maps/dir/?api=1&origin=<start>&destination=<destination>&waypoints=<station stops>&travelmode=driving
```

If station stops are available, they are passed as Google Maps waypoints. If no station stop is available, the route opens directly from start to destination.

## Run commands

```bash
flutter clean
flutter pub get
flutter run
```
