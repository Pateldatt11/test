# Map Type Selector Active Update

## What changed
- Kept the existing Mappls SDK map implementation intact.
- Activated the in-app map type/layers button on the map screen.
- The selector now reads the available Mappls styles from the active SDK key using `getMapplsAvailableStyles()`.
- The selected style is passed into `MapplsMap(mapplsStyle: ...)`.
- The selected style is saved in `SharedPreferences`, so the user gets the same map type after reopening the app.
- Added a visible count in the selector header:
  - Always includes `Default`.
  - Adds all styles returned by the Mappls SDK for the configured account/key.
- Forced safe native map rebuild after style switching by changing the map key per selected style. This prevents a selected style from not applying on some devices.
- Traffic toggle remains separate and still uses the SDK traffic layer methods.

## How many map types
The app has at least **1 map type**: Default.
Extra map types are loaded at runtime from Mappls. The exact count depends on what Mappls enables for the configured SDK key/account. The app displays the count inside the map type panel.

## User flow
Map Screen → Layers/Map Type button → select Default or any returned Mappls style.
