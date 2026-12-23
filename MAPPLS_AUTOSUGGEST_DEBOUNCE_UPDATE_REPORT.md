# Mappls Autosuggest Debounce + Cache Update

This update reduces text suggestion API usage on the Route Finder screen while keeping Mappls suggestions visible to the user.

## Files changed

- `lib/features/route_finder/route_finder_screen.dart`
- `lib/services/smart_map_service.dart`
- `lib/services/mappls_service.dart`

## Added in Route Finder

- Debounced Mappls suggestion calls with a 450ms typing pause.
- Minimum 3 useful characters before suggestions can run.
- In-memory client-side suggestion cache with a 15-minute TTL.
- Separate suggestion lists for start location and destination.
- Suggestion tiles under the input box with name and address.
- Selecting a suggestion fills the input and triggers normal distance calculation.
- The automatic route-distance preview still waits for a more complete place/address before calling route APIs.

## API saving behavior

- No API request is made for empty text, 1-character text, or 2-character text.
- Fast typing cancels previous pending requests.
- Repeated recent queries are served from local cache.
- Route-distance calculation remains stricter than suggestions, so it does not call Mappls for every partial word.
- A per-route search session token is generated in the Route Finder state so the full typing-to-route flow can be grouped locally.

## Important note

The Mappls native map rendering and existing navigation flow are unchanged. This update only optimizes text suggestions and place search usage.
