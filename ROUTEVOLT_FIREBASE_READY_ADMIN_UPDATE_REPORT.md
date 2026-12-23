# RouteVolt Firebase-Ready Admin Panel Update

This update turns the Dribbble-style web admin panel into a Firebase-ready admin panel while keeping RouteVolt's privacy-first aggregate analytics model.

## Added

- Firebase Auth email/password admin login.
- Admin role validation from `routevolt_admin_users/{uid}`.
- Sign-out action from the web admin top bar.
- System JSON to Firestore seed action from the System JSON screen.
- Anonymous Firebase Auth bootstrap for the mobile app so Firestore rules no longer need public writes.
- Locked Firestore rules for admin reads/writes and app aggregate writes.
- Aggregate-only analytics reads from:
  - `routevolt_analytics_daily`
  - `routevolt_hot_routes`
  - `routevolt_keyword_analytics`
  - `routevolt_station_search_analytics`
- Firebase fallback mode: if `.env` Firebase keys are empty, admin still opens using `assets/admin/routevolt_systems.json`.

## New files

```text
lib/admin/auth/admin_auth_service.dart
ROUTEVOLT_FIREBASE_READY_ADMIN_UPDATE_REPORT.md
```

## Updated files

```text
lib/main_admin.dart
lib/admin/admin_app.dart
lib/admin/services/admin_system_data_service.dart
lib/services/firebase_bootstrap_service.dart
lib/services/firebase_broker_service.dart
firebase/firestore.rules
pubspec.yaml
.env.example
```

## Admin setup

1. Add Firebase web config values to `.env`:

```env
ENABLE_FIREBASE=true
ENABLE_FIREBASE_BROKER=true
ENABLE_FIREBASE_ANONYMOUS_AUTH=true
FIREBASE_API_KEY=...
FIREBASE_WEB_APP_ID=...
FIREBASE_MESSAGING_SENDER_ID=...
FIREBASE_PROJECT_ID=...
FIREBASE_AUTH_DOMAIN=...
FIREBASE_STORAGE_BUCKET=...
FIREBASE_MEASUREMENT_ID=...
```

2. Enable Firebase Authentication providers:

```text
Email/Password for admin web login
Anonymous for mobile aggregate writes
```

3. Create the first admin user in Firebase Authentication.

4. Copy that user's Firebase UID and create this Firestore document:

```text
routevolt_admin_users/{uid}
```

Example:

```json
{
  "email": "admin@example.com",
  "name": "RouteVolt Super Admin",
  "role": "super_admin",
  "active": true
}
```

5. Deploy Firestore rules:

```bash
firebase deploy --only firestore:rules
```

6. Run admin web:

```bash
flutter run -d chrome -t lib/main_admin.dart
```

7. After login, open `System JSON` and click `Seed system JSON to Firebase` if your Firestore is empty.

## Privacy mode

Individual trip details are still not collected for admin analysis by default.

Disabled by default:

```env
ENABLE_PERSONAL_TRIP_CLOUD_SYNC=false
```

The admin reads aggregate city/state buckets only. It does not need exact trip lat/lng, route polyline, selected stops, or personal trip history.

## Admin roles

Supported role values:

```text
super_admin
operations_admin
support_admin
privacy_officer
security_admin
station_data_manager
analyst
```

## Collections

### Admin

```text
routevolt_admin_users/{uid}
routevolt_admin_audit_logs/{logId}
```

### Aggregate analytics

```text
routevolt_analytics_daily/{yyyyMMdd}
routevolt_hot_routes/{routeKey}
routevolt_keyword_analytics/{keywordKey}
routevolt_station_search_analytics/{areaKey}
```

### App broker

```text
routevolt_installations/{installationId}
  profile/current
  vehicles/active
  feedback_reports/{reportId}
  security_events/{eventId}
  events/{eventId}
  config/runtime
```

### Admin-managed operational data

```text
routevolt_config/mobile
routevolt_station_master/{stationId}
routevolt_support_tickets/{ticketId}
routevolt_privacy_requests/{requestId}
routevolt_incidents/{incidentId}
```
