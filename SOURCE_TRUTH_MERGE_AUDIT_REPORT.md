# Source Truth Merge Audit Report

Base source of truth:
`smart_multi_energy_route_finder_feedback_routevolt_theme_editor_fixed.zip`

## What was preserved exactly from source truth

- Full `android/` folder, including Gradle files, Mappls auth assets, native navigation notification resources, Kotlin foreground service, and AndroidManifest.
- Full map-related Dart folders/files:
  - `lib/features/map/`
  - `lib/services/mappls_service.dart`
  - `lib/services/smart_map_service.dart`
  - `lib/data/models/map_route_models.dart`
- Feedback/theme-editor files from the source-truth build were kept as the base.

## Safe Dart updates merged

- Smart Multi-Route Planner model/service:
  - `lib/data/models/route_candidate_model.dart`
  - `lib/services/multi_route_service.dart`
- Route result model integration:
  - `lib/data/models/route_result_model.dart`
- Route planning integration:
  - `lib/services/route_service.dart`
  - `lib/services/services.dart`
- Result/details UI integration:
  - `lib/features/result/route_result_screen.dart`
  - `lib/features/route_details/route_details_screen.dart`
  - `lib/features/route_finder/route_finder_screen.dart`
- SQLite trip-history/completion storage fix:
  - `lib/data/local/routevolt_local_database.dart`

## Storage behavior after this merge

- Completed trips save to SQLite `route_results`.
- Active/resume trip saves to SQLite `active_trips`.
- Multi-route does not store unused route geometry/steps.
- Only the selected/used route data is persisted fully.
- Candidate route options are saved only as lightweight metadata.
- Home/Trip Manager previews avoid parsing heavy route candidate data.

## Android / Gradle status

Gradle files are preserved from the source-truth zip. No Gradle/map/native Android file was intentionally edited.
