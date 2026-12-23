# API Setup - Mappls live-data build

This version uses one live provider for route logic:

| Feature | Provider | Key |
| --- | --- | --- |
| Place search / geocoding | Mappls REST | `MAPPLS_ACCESS_TOKEN` |
| Road route distance + duration | Mappls Route API | `MAPPLS_ACCESS_TOKEN` |
| EV/CNG/LNG/Hydrogen station POI lookup | Mappls Place Search | `MAPPLS_ACCESS_TOKEN` |
| Demo/local station fallback | Removed | None |

## Configure key

Set the key in `.env`:

```env
MAPPLS_ACCESS_TOKEN=your_mappls_static_key_here
```

The shared key is already added in this build.

## Important

Do not add `<` and `>` around the key in API URLs. For example, use:

```text
access_token=your_key_here
```

not:

```text
access_token=<your_key_here>
```

Enable the Search/Places and Routing APIs for the key in the Mappls dashboard. If a route or station search returns empty, the app does not inject dummy data; it shows the real empty result so testing is honest.
