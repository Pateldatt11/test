# Mappls-only build changes

- Removed all dummy/local seeded station fallback data.
- Deleted `lib/shared/dummy_data` from the active project.
- Route Finder no longer asks for manual distance.
- Start and destination names are resolved through Mappls.
- Road distance/duration are calculated through Mappls route API.
- Station lookup uses Mappls place text search/autosuggest queries for EV, CNG, LNG and Hydrogen.
- Station Finder empty state now clearly says Mappls returned no stations, instead of falling back to demo data.
- SmartMapService no longer falls back to Nominatim or OSRM for route/search logic.

Visible map tiles still render through the Flutter tile layer. The live calculation logic is Mappls-only.
