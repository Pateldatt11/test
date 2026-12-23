# Mappls Native Render Fix Report

## Problem found

The map screen was opening, but the map tiles were not rendering and the screen stayed as a light gray background.

The latest build had moved to the Flutter-only Mappls resource path. That avoided the duplicate `string/mappls_olf_data` build error, but it also removed the official app-level Mappls Android services plugin path that your older working ZIP used.

For this project and Mappls config pair, the working setup is:

- `.a.conf` and `.a.olf` in `android/app/`
- same config pair also kept in `android/app/src/main/assets/`
- project-level Mappls Maven repository
- project-level `classpath("com.mappls.services:mappls-services:1.0.0")`
- app-level plugin `id("com.mappls.services.android")`
- `minSdk = 21`

## Build conflict fixed

`mappls_gl 2.0.5` also generates Mappls auth resources from the same config pair. When the official app-level plugin is restored, both paths generate:

```text
string/mappls_olf_data
```

That causes the Android duplicate resource merger error.

This ZIP keeps the official app-level Mappls plugin for runtime map rendering and removes only the duplicate Flutter-plugin-generated `values.xml` immediately before Android resource merging.

## Files changed

- `android/build.gradle.kts`
- `android/app/build.gradle.kts`
- refreshed Mappls config pair in:
  - `android/app/`
  - `android/app/src/main/assets/`

## Build command

```powershell
flutter clean
Remove-Item -Recurse -Force build -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force .dart_tool -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force android\.gradle -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force android\app\build -ErrorAction SilentlyContinue

flutter pub get
flutter build apk --release --build-name=2.3.2
```

## Important final check

If the APK builds but the map is still gray, then the remaining cause is not Dart UI code. It is one of these runtime Mappls auth conditions:

1. config pair is not generated for package `com.example.smart_multi_energy_route_finder`;
2. config pair SHA-256 does not match the signing certificate used by this build;
3. device cannot reach Mappls tile/auth endpoints;
4. Mappls account/style entitlement issue.

For local release testing, this project signs release builds with the debug signing config. Therefore the Mappls config must be downloaded for the debug certificate SHA-256. For Play Store release, download a new Mappls config pair for the real release keystore SHA-256.
