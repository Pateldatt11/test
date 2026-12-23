# Dashboard + First-Time Vehicle Portfolio Integration

This build integrates the requested vehicle onboarding and dashboard flow into the provided `smart_multi_energy_route_finder_vehicle_portfolio_nav_popup.zip` project.

## Added / changed

- Splash `Start Planning` now checks local onboarding state.
- First app launch opens Vehicle Portfolio.
- After the portfolio has been seen once, Splash opens Home Dashboard directly.
- Vehicle Portfolio remains manually accessible from:
  - Bottom navigation `Vehicles` tab
  - Hamburger drawer
- Home screen is now a dashboard showing:
  - Owned vehicle count
  - Completed trips count
  - Total planned trip km
  - Estimated km saved using the app
  - Active vehicle summary
  - Saved/resumable trip
  - Recent completed trip cards
- Vehicle Portfolio starts empty for real users instead of seeding demo vehicles.
- Add Vehicle opens Vehicle Setup directly.
- Vehicle Setup includes selectable vehicle type and energy type chips.

## Files changed

- `lib/features/splash/splash_screen.dart`
- `lib/features/home/home_screen.dart`
- `lib/features/vehicle_portfolio/vehicle_portfolio_screen.dart`
- `lib/features/vehicle_setup/vehicle_setup_screen.dart`
- `lib/services/vehicle_portfolio_service.dart`

## Recommended verification

```powershell
flutter clean
flutter pub get
flutter analyze
flutter run
```
