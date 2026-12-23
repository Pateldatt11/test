# Mappls Loading Banner Layout Fix

## Issue
A large diagnostic card saying "Loading Mappls live map" was being shown below the destination header / turn-by-turn guidance card after the map style watchdog timed out. This made the navigation screen look broken and covered the map area.

## Fix
- Removed the large map loading/status banner from the visible map layer.
- Kept the real `MapplsMap` widget as the full-screen base map.
- The turn-by-turn card remains directly under the destination header only when in-app navigation is active.
- The map loading watchdog no longer places UI on top of the route/navigation area.
- Kept the small missing-coordinate message only for non-navigation preview cases.
- Cleaned the duplicate `if (showStatusCard)` in the fallback canvas helper.

## Note
If the map tiles are still blank after this UI fix, the next check is still Mappls account/config validation: `.a.conf` and `.a.olf` must match the APK package name and signing SHA-256, and the device must have internet access.
