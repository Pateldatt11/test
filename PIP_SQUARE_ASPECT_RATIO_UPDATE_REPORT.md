# PiP Square Aspect Ratio Update

Updated the Android Picture-in-Picture window aspect ratio to `1:1` for RouteVolt live navigation.

## Changed
- `MainActivity.kt` now uses `Rational(1, 1)` for PiP.
- Existing live navigation PiP UI remains active and still shows destination, distance, ETA, energy type, live status, next instruction, progress, and stop status.

## Not changed
- Mappls SDK setup.
- Map initialization.
- Route drawing logic.
- Gradle Mappls plugin/configuration.
- API/routing behavior.
