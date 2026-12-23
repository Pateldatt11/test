# Mappls Android map visibility fix

This package keeps the existing app flow and fixes the Android navigation screen so it no longer stays empty when Mappls is still initializing.

## What was changed

- `lib/features/map/map_screen.dart`
  - Added a Mappls loading watchdog.
  - Added a visual route-map fallback layer only while the native Mappls style is not ready.
  - Kept the real `MapplsMap` widget as the primary live map.
  - Removed a duplicated `scrollGesturesEnabled` argument.
- `android/app/src/main/AndroidManifest.xml`
  - Added `ACCESS_NETWORK_STATE`.
  - Enabled app-level hardware acceleration and cleartext traffic support for SDK/network compatibility.
- `android/app/build.gradle.kts`
  - Kept Android `minSdk` at 21, matching Mappls SDK v2 requirements.

## Important

For the native Mappls map to render, the two Mappls Android configuration files must be valid for this exact app:

- Package name: `com.example.smart_multi_energy_route_finder`
- Debug/release signing certificate SHA-256 used to build the APK

The files must remain here:

- `android/app/*.a.conf`
- `android/app/*.a.olf`

If the screen still shows the fallback card after 7 seconds, generate fresh Android configuration files from the Mappls dashboard for your current package name and SHA-256, then replace the files in `android/app/`.
