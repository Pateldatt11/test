# RouteVolt Admin Web Dashboard — Dribbble-Style Analytics Update

## What changed

The web admin panel was restyled into a premium analytics dashboard inspired by the provided Dribbble reference while keeping RouteVolt's own privacy-first data model.

## Updated files

- `lib/admin/admin_app.dart`
- `lib/admin/widgets/admin_cards.dart`
- `ROUTEVOLT_ADMIN_DRIBBBLE_STYLE_UPDATE_REPORT.md`

## Design changes

- Warm off-white analytics canvas.
- Charcoal compact sidebar.
- Terracotta/orange primary action and highlight cards.
- Sage/green secondary analytics accents.
- Large hero analytics card.
- Rounded KPI tiles with trend chips.
- Donut chart for demand mix.
- Bar chart for hot route corridors.
- Progress bars for station shortage signals.
- Cleaner tables with rounded containers.
- Compact responsive side navigation for smaller web widths.

## Data/privacy behavior preserved

The admin panel still uses aggregate-only analytics:

- No individual trip detail screen.
- No exact origin/destination coordinates.
- No route polyline display.
- No selected station timeline display.
- No personal trip history in admin.
- Reads `assets/admin/routevolt_systems.json` as system fallback.
- Reads aggregate Firestore collections when available:
  - `routevolt_analytics_daily`
  - `routevolt_hot_routes`
  - `routevolt_keyword_analytics`
  - `routevolt_station_search_analytics`

## Run admin web

```bash
flutter run -d chrome -t lib/main_admin.dart
```

## Build admin web

```bash
flutter build web -t lib/main_admin.dart
```

## Notes

Flutter/Dart tools were not available in the packaging environment, so `flutter analyze` and `flutter build web` could not be executed here. The source files were updated directly and repackaged into the full project zip.
