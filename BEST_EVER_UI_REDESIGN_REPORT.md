# RouteVolt UI Redesign Update

## Applied UI upgrades

- Rebuilt the shared visual system around a premium glassmorphism + aurora background style.
- Added animated screen reveal on all `ReferencePage` based screens.
- Added live animated aurora background painter for responsive mobile/tablet/desktop layouts.
- Upgraded cards with blur glass panels, soft depth shadows, tap press animation, fade/slide entrance animation, and rounded premium corners.
- Upgraded primary CTA buttons with animated neon glow and stronger visual hierarchy.
- Upgraded top bars and pills with glass styling and better spacing.
- Redesigned splash screen with animated entrance, hero image card, cockpit label overlay, and premium route-planning copy.
- Redesigned bottom navigation with floating glass style, animated selected tab, glow, and better icon choices.
- Improved app theme typography, input fields, button shape, outlines, and Material ripple behavior.
- Fixed profile bottom-nav selected index from `4` to `3` so Profile highlights correctly.
- Kept existing routing, Mappls logic, station/operator matching, and navigation flow unchanged.

## Main files updated

- `lib/core/constants/app_colors.dart`
- `lib/core/theme/app_theme.dart`
- `lib/core/widgets/reference_ui.dart`
- `lib/core/widgets/modern_nav_bar.dart`
- `lib/core/widgets/app_ui.dart`
- `lib/features/splash/splash_screen.dart`
- `lib/features/profile/profile_screen.dart`
- `lib/features/splash/widgets/splash_route_pattern.dart`

## Notes

This update is UI-focused. It does not change the business logic, route calculation flow, Mappls SDK setup, station API flow, operator-state matching script, or existing navigation arguments.

Run after extracting:

```bash
flutter clean
flutter pub get
flutter analyze
flutter run
```
