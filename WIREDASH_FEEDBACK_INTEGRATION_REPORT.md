# Wiredash Feedback Integration Report

Added Wiredash screenshot feedback into RouteVolt.

## Added
- `wiredash: ^2.6.1` dependency.
- Root `MaterialApp` wrapped with `Wiredash` when `.env` contains `WIREDASH_PROJECT_ID` and `WIREDASH_SECRET`.
- Feedback & Report screen added to the drawer.
- Screenshot/annotation report button launches Wiredash.
- Existing manual RouteVolt report form remains as fallback/offline draft.

## Required setup
Add these values from the Wiredash Console to `.env`:

```env
WIREDASH_PROJECT_ID=your_project_id
WIREDASH_SECRET=your_sdk_secret
```

Then run:

```powershell
flutter clean
flutter pub get
flutter build apk --release --build-name=1.4.7
```

## Safety
No Gradle, Mappls SDK, auth, map rendering, notification, PiP, or trip database logic was changed.
