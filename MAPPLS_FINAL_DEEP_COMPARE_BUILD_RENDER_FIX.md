# Mappls Final Deep Compare Build/Render Fix

## Compared ZIPs

- Working/reference ZIP: smart_multi_energy_route_finder_mappls_gradle_config_fixed.zip
- Latest/features ZIP: smart_multi_energy_route_finder_working_map_exact_gradle_with_features.zip

## Build error observed

```text
[string/mappls_olf_data]
build/app/generated/res/mappls-services/release/values/values.xml
build/generated/res/mappls-flutter-services/release/values/values.xml
Duplicate resources
```

## Root cause

The latest/features ZIP still applied the native Android Mappls Gradle processor:

```kotlin
id("com.mappls.services.android")
```

and the root build file still included:

```kotlin
classpath("com.mappls.services:mappls-services:1.0.0")
```

At the same time, the Flutter `mappls_gl` plugin generated its own Mappls resource output:

```text
build/generated/res/mappls-flutter-services/...
```

That means two processors generated the same resource:

```text
string/mappls_olf_data
```

This happens before Dart code runs and before the app contacts the Mappls server.

## Correct setup used in this ZIP

This ZIP uses the Flutter Mappls path only:

- Kept: `mappls_gl` Flutter dependency.
- Kept: `android/app/src/main/assets/.a.conf`.
- Kept: `android/app/src/main/assets/.a.olf`.
- Kept: `androidResources.noCompress += listOf("conf", "olf")`.
- Kept: package name `com.example.smart_multi_energy_route_finder`.
- Removed: app plugin `com.mappls.services.android`.
- Removed: root classpath `com.mappls.services:mappls-services:1.0.0`.
- Removed: all Mappls duplicate-resource delete hooks.

## Feature code kept

The waypoint/route feature code remains in place:

- Start marker/timeline.
- A/B/C station waypoints.
- Destination marker/timeline.
- Multi-station route list.
- Station delete from timeline.
- Google Maps waypoint handoff.
- Mappls route request through selected waypoints.

## Expected result

Release build should no longer create both `mappls-services` and `mappls-flutter-services` generated resource folders.
Only `mappls-flutter-services` should remain, so `string/mappls_olf_data` should no longer be duplicated.
