# RouteVolt Firebase-ready update

## What changed

This build keeps the existing Mappls/Gradle setup intact and adds an optional Firebase Firestore broker layer.

Added:

- `lib/services/firebase_bootstrap_service.dart`
- `lib/services/firebase_broker_service.dart`
- Firestore sync hooks for:
  - app installation registration
  - security-check events
  - profile saves
  - active vehicle saves
  - active trip saves
  - completed trip history
  - station search snapshots
  - feedback/report records
- `.env.example` Firebase variables
- `firebase.json`
- `firebase/firestore.rules`
- `firebase/firestore.indexes.json`

## Design

The app is still safe when Firebase is missing or offline:

1. SQLite/shared preferences remain the local source for user flow.
2. Firestore writes are best-effort and never block the UI.
3. Firestore persistence is enabled when Firebase initializes successfully.
4. Firebase can be configured through `.env` without requiring `google-services.json`.

## Firestore structure

Default collection names:

```text
routevolt_installations/{installationId}
routevolt_installations/{installationId}/profile/current
routevolt_installations/{installationId}/vehicles/active
routevolt_installations/{installationId}/trips/active
routevolt_installations/{installationId}/trip_history/{tripId}
routevolt_installations/{installationId}/station_searches/{searchId}
routevolt_installations/{installationId}/feedback_reports/{reportId}
routevolt_installations/{installationId}/security_events/{autoId}
routevolt_config/mobile
```

## Setup

Fill these in `.env`:

```env
ENABLE_FIREBASE=true
ENABLE_FIREBASE_BROKER=true
FIREBASE_API_KEY=...
FIREBASE_ANDROID_APP_ID=...
FIREBASE_MESSAGING_SENDER_ID=...
FIREBASE_PROJECT_ID=...
FIREBASE_STORAGE_BUCKET=...
```

Then deploy rules if using Firebase CLI:

```powershell
firebase deploy --only firestore:rules,firestore:indexes
```

## Production note

The included Firestore rules are starter/test rules so the app can be tested without Firebase Auth. Before production, restrict writes using Firebase Auth, App Check, custom claims, or a Cloud Functions validation layer.
