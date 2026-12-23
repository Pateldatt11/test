# UI Redesign + Generated Assets

Implemented a refreshed Smart Multi-Energy Route Finder UI inspired by the supplied reference image while keeping the app original.

## Added generated assets
- `assets/images/app_logo.png`
- `assets/images/hero_multi_energy_car.png`
- `assets/images/station_greencharge.png`
- `assets/images/map_route_preview.png`

## UI updates
- Splash screen redesigned with app logo, hero vehicle artwork, energy background pattern, and Get Started CTA.
- App brand logo now uses generated PNG asset with fallback icon.
- Vehicle setup range hero now includes generated vehicle/charging artwork.
- Map screen compile fix: `LatLngBounds` now uses `fm.LatLngBounds.fromPoints(...)` for `flutter_map` v8.

## Existing real-data behavior preserved
- Mappls REST search/routing/station logic remains real-data based.
- Real GPS mode remains enabled for navigation and station finder.
- Nearby station cap remains 8 results.
- Lite map mode remains default to reduce Mappls vector tile/token use.

Note: This redesign does not copy Google Maps branding or protected UI exactly; it implements a similar navigation experience with original styling.
