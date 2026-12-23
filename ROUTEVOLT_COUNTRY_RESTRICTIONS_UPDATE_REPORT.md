# RouteVolt Admin Country Restrictions Update

## Added

- New admin section: **Country Restrictions**.
- Full country list asset: `assets/admin/routevolt_countries.json`.
- Runtime country restriction service: `lib/services/country_restriction_service.dart`.
- Firebase-ready config saved under `routevolt_config/mobile`.

## Firebase config fields

```json
{
  "COUNTRY_RESTRICTION_ENABLED": true,
  "COUNTRY_RESTRICTION_MODE": "india_only",
  "COUNTRY_RESTRICTION_ALLOWED_COUNTRIES": [
    { "name": "India", "iso2": "IN", "iso3": "IND" }
  ],
  "COUNTRY_RESTRICTION_APPEND_TO_QUERY": true,
  "COUNTRY_RESTRICTION_BLOCK_OUT_OF_COUNTRY_COORDS": true,
  "COUNTRY_RESTRICTION_ALLOW_GLOBAL_FALLBACK": false
}
```

## Modes

- `india_only`: default production-safe mode.
- `selected_countries`: choose one or more countries from the admin panel list.
- `global`: disables the country lock.

## App behavior controlled by this setting

- Mappls place search/geocode query country suffix.
- Mappls autosuggest query country suffix.
- Mappls REST `region` parameter.
- Route API country/coordinate guard.
- Station POI search country/coordinate guard.
- eLoc/place-detail resolution region.
- Station result coordinate filtering for India-only mode.
- Aggregate analytics document keys include the active country scope.

## Privacy behavior preserved

- No individual trip detail collection.
- No route polyline stored in admin analytics.
- No selected stop timeline stored in admin analytics.
- Route, keyword and station analytics remain aggregate-only.
