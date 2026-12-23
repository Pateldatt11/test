# Mappls search fetch fix

This build fixes the repeated Mappls error:

```text
ClientException: Failed to fetch, uri=https://atlas.mappls.com/api/places/autosuggest/json...
```

## What changed

1. Removed the legacy `atlas.mappls.com/api/places/autosuggest/json` route/place lookup endpoint.
2. Route Finder now resolves start and destination primarily through:
   - `https://search.mappls.com/search/address/geocode`
   - then `https://search.mappls.com/search/places/textsearch/json`
3. Autosuggest is no longer used for start/destination route calculation.
4. `hyperLocal=true` is no longer used for city/destination route search, so searches like `Surat` are not incorrectly biased around Ahmedabad.
5. Station search still uses Mappls real data only; it tries text search first and only uses autosuggest when text search returns no result for that station query.
6. Search results are cached:
   - successful place search: 10 minutes
   - failed place search: 45 seconds
7. Debug logs now mask the `access_token` so the key is not printed in the console.

## Important

If you test on Flutter Web and any Mappls REST endpoint still shows `ClientException: Failed to fetch`, that is usually browser/CORS/network blocking. Test the same app on Android emulator or a real Android device. For a production Flutter Web build, use a small backend proxy or Cloud Function for Mappls REST calls instead of calling the REST API directly from the browser.

## Test URLs

Geocode test:

```text
https://search.mappls.com/search/address/geocode?address=Surat&region=IND&access_token=YOUR_KEY
```

Route test with eLocs:

```text
https://route.mappls.com/route/direction/route_adv/driving/GWRWKL;DESTINATION_ELOC?access_token=YOUR_KEY&region=IND&rtype=0&steps=false&overview=full&geometries=polyline
```
