# Full modern UI rebuild

This build rebuilds the app screens around the supplied mobile UI reference.

## Added / rebuilt screens

- Splash / onboarding screen with generated hero art.
- Home dashboard with quick actions.
- Vehicle setup screen for vehicle, energy, full range and current level.
- Route finder screen with live GPS/manual start and Mappls name-only destination resolving.
- Route summary screen with range, stops, risk and map actions.
- Route details screen with route timeline and stop breakdown.
- Nearby stations screen with max 8 live stations.
- Station details screen with station image, chips and station metadata.
- Map screen with modern controls, lite map mode and Mappls vector mode option.
- Profile/settings screen explaining real-data mode, GPS mode and API saving rules.

## Navigation

A new reusable `ModernNavBar` was added and wired across Home, Route, Stations, Map and Profile.

## Assets

Generated assets are included in `assets/images/`:

- `app_logo.png`
- `hero_multi_energy_car.png`
- `station_greencharge.png`
- `map_route_preview.png`
- `onboarding_full_hero.png`
- `route_summary_art.png`
- `success_route_art.png`

## Real data behavior

- No dummy station fallback.
- Start location uses real GPS by default.
- If GPS is off or permission is denied, the app opens a GPS/settings popup.
- Route search resolves names through Mappls REST.
- Nearby station results are capped to 8.
- Text Search fallback remains disabled unless `MAPPLS_TEXT_SEARCH_FALLBACK=true` is set.
