# RouteVolt India State / Union Territory Restrictions Update

## Summary

Added an India sub-region restriction layer on top of the existing Firebase country restriction system.

The admin panel can now control whether the app works across all India or only selected Indian states / union territories.

## New admin control

Admin Panel → Country Restrictions now includes:

- Country restriction control
- India state / union territory restriction
- 28 states + 8 union territories from `assets/admin/routevolt_india_regions.json`
- Selected state/UT chips
- Query suffix control
- Coordinate blocking control
- Firebase save to `routevolt_config/mobile`

## New asset

```text
assets/admin/routevolt_india_regions.json
```

Contains:

```text
28 states
8 union territories
coarse bounds for app-side filtering
aliases for common names/codes
```

Bounds are coarse guard boxes for API/search filtering. They are not legal boundary files.

## New Firebase config fields

```text
INDIA_REGION_RESTRICTION_ENABLED
INDIA_REGION_RESTRICTION_MODE
INDIA_REGION_RESTRICTION_ALLOWED_REGIONS
INDIA_REGION_RESTRICTION_APPEND_TO_QUERY
INDIA_REGION_RESTRICTION_BLOCK_OUT_OF_REGION_COORDS
```

Example Firestore config:

```json
{
  "COUNTRY_RESTRICTION_ENABLED": true,
  "COUNTRY_RESTRICTION_MODE": "india_only",
  "COUNTRY_RESTRICTION_ALLOWED_COUNTRIES": [
    { "name": "India", "iso2": "IN", "iso3": "IND" }
  ],
  "INDIA_REGION_RESTRICTION_ENABLED": true,
  "INDIA_REGION_RESTRICTION_MODE": "selected_regions",
  "INDIA_REGION_RESTRICTION_ALLOWED_REGIONS": [
    {
      "name": "Gujarat",
      "code": "GJ",
      "type": "state"
    }
  ],
  "INDIA_REGION_RESTRICTION_APPEND_TO_QUERY": true,
  "INDIA_REGION_RESTRICTION_BLOCK_OUT_OF_REGION_COORDS": true
}
```

## Applied app-side

The existing app API calls already route through `CountryRestrictionService`. This update extends that service so the same calls now also obey selected India state/UT rules.

Applied to:

- Mappls autosuggest
- Mappls place search/geocode
- Mappls text search fallback
- Route origin/destination coordinate guard
- Route waypoint coordinate guard
- Station POI search coordinate guard
- Station result filtering
- eLoc/place-detail coordinate resolution guard
- Aggregate analytics scope key

## Privacy model

Still aggregate-only for admin analytics:

- No individual trip detail screen
- No route polyline in admin analytics
- No exact origin/destination lat-lng in admin analytics
- No selected station sequence in admin analytics

## Default behavior

Default remains safe:

```text
Country: India only
India regions: All India
```

Admin can later switch to:

```text
India only + Gujarat only
India only + Gujarat + Maharashtra
India only + Delhi + Haryana + Uttar Pradesh
Selected countries + India state/UT restrictions
Global mode disables India state/UT restrictions
```
