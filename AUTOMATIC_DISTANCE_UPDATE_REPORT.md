# Automatic Distance Calculation Update

Updated the Route Finder screen so the destination distance is calculated automatically.

## What changed

- Removed the visible manual distance input from the Route Finder UI.
- Added automatic road-distance preview using Mappls route calculation.
- Distance recalculates automatically when:
  - destination text changes,
  - manual start location changes,
  - GPS start location is detected/refreshed,
  - user switches between GPS and manual start.
- GPS ON: app uses live current coordinates to calculate road distance.
- GPS OFF / permission denied: app asks for manual start address and calculates distance using Mappls search + route API.
- Route result now uses calculated Mappls road distance.
- If live route result fails, the app only falls back to the last automatic calculated distance; it no longer uses a user-entered manual distance.
- If no automatic distance can be calculated, app shows an error instead of creating a fake-distance route.

## Files updated

- `lib/features/route_finder/route_finder_screen.dart`

## Run commands

```bash
flutter clean
flutter pub get
flutter run
```
