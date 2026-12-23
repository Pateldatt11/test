# Responsive Splash, Image, and Navigation Update

## Updated areas

- `lib/features/splash/splash_screen.dart`
- `lib/core/widgets/modern_nav_bar.dart`
- Bottom navigation usage in:
  - `lib/features/home/home_screen.dart`
  - `lib/features/profile/profile_screen.dart`
  - `lib/features/station_finder/station_finder_screen.dart`
  - `lib/features/vehicle_portfolio/vehicle_portfolio_screen.dart`
  - `lib/features/vehicle_portfolio/saved_vehicle_manager_screen.dart`
- Added optimized splash asset:
  - `assets/images/route_volt_splash_bg_optimized.webp`

## Splash screen changes

- Replaced the heavy splash PNG runtime usage with an optimized WebP background.
- Added responsive cache width loading with `cacheWidth` so Flutter decodes an image closer to the screen size.
- Added responsive sizing for:
  - logo
  - `ROUTE VOLT` title
  - fuel text band
  - subtitle
  - loading text
  - tiny loading bar
- Added different layout metrics for narrow, short, tablet, and landscape screens.
- Reduced splash delay to 1.05 seconds while keeping profile-first navigation.
- Kept fuel text between title and subtitle.

## Navigation bar changes

- Removed per-screen hardcoded outer padding around the bottom navigation bar.
- Moved spacing, safe-area handling, width constraints, and compact behavior into `ModernNavBar` itself.
- Added responsive behavior for:
  - tiny screens below 340 px width
  - compact phones
  - normal phones
  - tablets and wide screens
- On very small screens, the nav bar automatically hides labels to prevent overflow.
- On wider screens, the nav bar is centered and constrained to a premium max width.
- Navigation bar now checks profile completion before opening protected main screens.
- If profile is incomplete, it sends the user to the Profile screen and shows: `Please fill the profile first.`

## Gradle

No Gradle files were changed.
