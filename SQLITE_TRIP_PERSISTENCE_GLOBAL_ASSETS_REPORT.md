# SQLite Trip Persistence + Global Station Asset Update

## Fixed

- Active trip data now persists in SQLite instead of being lost when Android kills/recreates the app process.
- The one-hour idle cleanup no longer deletes SQLite trip history, active trip, timeline data, or station data.
- The one-hour cleanup only clears temporary Mappls REST response cache.
- A saved trip card now appears on the Home screen when an active trip exists, so the user can resume the route/timeline.

## SQLite storage added

SQLite table added:

```sql
active_trips(
  id TEXT PRIMARY KEY,
  data TEXT NOT NULL,
  timeline_data TEXT NOT NULL,
  station_data TEXT NOT NULL,
  updated_at TEXT NOT NULL
)
```

The app stores:

- vehicle data
- origin and destination data
- route distance and ETA
- route points
- turn-by-turn route steps
- selected/automatic timeline stop
- skipped stop state
- all reachable station data
- timeline JSON for Start -> Recharge/Refuel -> Destination

## App lifecycle behavior

- Screen off: data remains saved.
- App background/foreground: data remains saved.
- Android process kill/recreate: active trip can be resumed from SQLite.
- After one hour idle: only temporary API cache is cleared to save stale API data usage.
- User can clear saved trip manually from the Home screen.

## Global station fallback images

Added category fallback assets:

- `assets/images/global_ev_station.png`
- `assets/images/global_cng_station.png`
- `assets/images/global_lng_station.png`
- `assets/images/global_hydrogen_station.png`

Operator images are still shown only when the operator/player match succeeds. If no known operator/player is matched, the app now uses the global image for that station category.
