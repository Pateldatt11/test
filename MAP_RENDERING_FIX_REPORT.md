# Map Rendering Fix Report

Compared against the earlier map-working build: `smart_multi_energy_route_finder_vehicle_portfolio_nav_popup (1).zip`.

## Result
The native Mappls implementation files, Android Mappls asset files, Android manifest, Gradle files, and Mappls services were matched against the map-working build.

## Actual cause found
The latest build had route/profile wrapping around screens. The `/map` route was being created through a profile gate placeholder before the real `MapScreen`. That is risky for Mappls because `MapplsMap` is a native Android PlatformView and should be created on a stable direct Flutter route.

The latest responsive nav also used a short profile timeout and `pushReplacementNamed`. This could block or replace the map route before the native map surface finished attaching.

## Fixes applied
- `/map` route is now direct: `MaterialPageRoute(builder: (_) => MapScreen(...))`.
- Removed global profile gate from `AppRoutes`.
- Navigation now uses `Navigator.pushNamed(...)` instead of route replacement for bottom nav actions.
- Removed the 650ms profile timeout in the nav bar.
- Restored `main.dart` startup order from the map-working build so Mappls/Firebase/local storage initialization behavior matches the build where map worked.
- Copied all Mappls/map/location/route rendering files and Android Mappls config files from the working build.

## Not changed
- Gradle files were not modified compared with the working map build.
- Mappls `.a.conf` and `.a.olf` files are unchanged from the working map build.
