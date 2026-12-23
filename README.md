# Smart Multi-Energy Route Finder

Flutter app for EV, CNG, LNG and Hydrogen route planning with the modern reference UI, responsive layouts, high-resolution assets, live Mappls routing, station lookup and navigation preview.

## What is fixed in this build

- Home selection now passes the selected vehicle and energy type into Vehicle Setup.
- Vehicle Setup range and battery/fuel percentage are editable and update the available range live.
- Route Finder now calculates a live Mappls route when API/GPS data is available, and falls back to the typed manual distance instead of crashing.
- Route Summary, Route Details, Navigation Ready, Station Finder and Station Details now use real `RouteResultModel` and `StationModel` values instead of hard-coded demo values.
- Map View uses the Mappls native map screen for road-route drawing, stations, current location, traffic toggle, preview navigation and reroute handling.
- UI pages are centered and constrained for large screens while still adapting to small phones.
- Low-resolution reference images have been replaced/upscaled for better xxhdpi/xxxhdpi display quality.

## API setup

Put your Mappls access token/static key in `.env`:

```env
MAPPLS_ACCESS_TOKEN=YOUR_MAPPLS_ACCESS_TOKEN
MAPPLS_STATIC_KEY=YOUR_MAPPLS_STATIC_KEY
MAPPLS_TEXT_SEARCH_FALLBACK=true
```

Android Mappls config files are kept in `android/app/`. Do not also apply the Mappls Android Gradle plugin in `android/app/build.gradle.kts`, otherwise release builds can fail because of duplicate resources.

## Run

```bash
flutter clean
flutter pub get
flutter run
```

For Android release testing:

```bash
flutter build apk --release
```

If the device denies location permission, the app still opens and uses the manual distance fallback so the UI flow remains testable.
