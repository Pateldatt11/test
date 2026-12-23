# Mappls API usage optimization

This build limits nearby station results and reduces repeated Mappls API calls.

## Nearby station result limit

The app now shows a maximum of **8 nearby/reachable stations** everywhere:

- route result station list
- station finder refresh
- map station markers
- route-based station recommendations

The constant is in:

```dart
lib/services/station_service.dart
StationService.nearbyStationLimit = 8
```

## Reduced Route ADV API Non Traffic usage

The app reduces Route ADV calls by:

1. Reusing the route returned by Route Finder when opening the in-app navigation map.
2. Caching successful routes for 15 minutes.
3. Caching failed routes for 60 seconds, so the same failed route is not requested repeatedly.
4. Increasing reroute cooldown from 25 seconds to 90 seconds.
5. Increasing off-route threshold from 180 m to 350 m before reroute.
6. Resolving station eLocs using place detail first, and using Route ADV as a limited fallback only.
7. Resolving at most 3 station eLocs per station search response.

## Reduced Text Search API usage

The app reduces Text Search calls by:

1. Route start/destination now uses Mappls Geocode only by default.
2. Text Search fallback for route start/destination is disabled unless this env flag is set:

```env
MAPPLS_TEXT_SEARCH_FALLBACK=true
```

3. Nearby station search now uses one strong query per energy type:

- EV: `EV charging station`
- CNG: `CNG station`
- LNG: `LNG station`
- Hydrogen: `hydrogen fuel station`

4. Autosuggest is no longer used for station search.
5. Station search results are cached for 15 minutes using rounded location + energy type + vehicle type.

## Important

Reducing API usage can reduce result coverage slightly. The app is configured for lower quota usage and stable student/internship demo behavior. For production, you can enable more fallback queries only when quota is available.
