# RouteVolt Web Admin Panel Update

## What was added

A separate Flutter web admin entry was added without changing the normal mobile app entry.

### New entry point

```bash
flutter run -d chrome -t lib/main_admin.dart
flutter build web -t lib/main_admin.dart
```

### New files

```text
lib/main_admin.dart
lib/admin/admin_app.dart
lib/admin/models/admin_system_snapshot.dart
lib/admin/services/admin_system_data_service.dart
lib/admin/widgets/admin_cards.dart
assets/admin/routevolt_systems.json
```

## Admin modules included

```text
Dashboard
Route Analytics
Keyword Analytics
Station Search Analytics
Station Master placeholder
Feedback & Tickets placeholder
Security Monitor placeholder
Remote Config placeholder
Privacy & Compliance
System JSON mapping
```

## System JSON

The admin panel reads:

```text
assets/admin/routevolt_systems.json
```

This file is used as the admin schema and fallback analytics source. If Firebase is configured and available, the admin panel overlays live aggregate Firestore collections on top of the JSON fallback.

## Privacy-first analytics change

The Firebase broker was updated so admin analytics does not need individual trip details.

### No longer written by default

```text
routevolt_installations/{id}/trips/active
routevolt_installations/{id}/trip_history/{tripId}
individual route points
origin/destination latitude-longitude
selected stations/timeline stops
personal trip history
```

Personal trip cloud sync is now disabled by default:

```text
ENABLE_PERSONAL_TRIP_CLOUD_SYNC=false
```

## New aggregate collections

```text
routevolt_analytics_daily/{yyyyMMdd}
routevolt_hot_routes/{routeKey}
routevolt_keyword_analytics/{keywordKey}
routevolt_station_search_analytics/{areaKey}
```

These collections store only aggregated and bucketed analytics.

## Data collected for route analytics

```text
origin city/state bucket
destination city/state bucket
vehicle type
energy type
risk level
distance bucket
station count bucket
search count
completion count
```

## Data collected for keyword analytics

```text
normalized keyword
search type: destination/station
total searches
zero-result count
top city bucket
```

## Data collected for station analytics

```text
city/state bucket
energy type
vehicle type
radius bucket
station count bucket
total searches
zero-result count
station count sum
```

## Firestore rules update

Rules now include read/write support for aggregate analytics collections so the current app can test web admin analytics. Production should later replace these test-friendly rules with Firebase Auth, App Check and Cloud Functions.
