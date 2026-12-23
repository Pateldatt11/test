# Android Debugging Protection Implementation

Implemented a release/profile Android security gate for RouteVolt.

## Added

- `assets/lottie/debugging_screen.json`
- `lib/services/android_security_guard_service.dart`
- `lib/features/security/android_security_block_screen.dart`

## Updated

- `lib/main.dart`
- `android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/MainActivity.kt`
- `pubspec.yaml`

## Behavior

- Flutter debug builds are allowed so development remains possible.
- Profile/release Android builds check native device/debugging state before Firebase/local DB bootstrap.
- If unsafe state is detected, the app shows a full-screen RouteVolt Security Protection screen with the supplied Lottie animation.
- The screen shows active issues and provides Settings, Recheck, and Exit app actions.

## Native checks

- USB debugging enabled
- Debugger attached
- Debuggable app build flag
- Developer options enabled
- Basic root / `su` detection

## Locked areas

No map, Mappls service, Gradle, or route rendering files were changed.
