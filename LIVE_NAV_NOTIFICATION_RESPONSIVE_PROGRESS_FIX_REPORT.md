# Live Navigation Notification Responsive Progress Fix

Applied for the RouteVolt custom navigation notification.

## Fixed

- Removed the extra system progress line shown outside the custom notification card.
- Kept only the custom in-card progress line.
- Increased the custom progress line thickness:
  - Collapsed card: 8dp
  - Expanded/heads-up card: 9dp
- Made the heads-up notification use the full custom expanded card so the in-app and lock-screen versions stay visually consistent.
- Re-centered the dynamic turn arrow:
  - Larger responsive arrow bubble
  - CenterInside scaling
  - Center gravity on the arrow ImageView
- Improved notification layout responsiveness using weighted text sections, max line limits, ellipsis, and stable fixed icon zones.

## Changed files

- android/app/src/main/kotlin/com/example/smart_multi_energy_route_finder/NavigationForegroundService.kt
- android/app/src/main/res/layout/notification_live_navigation_collapsed.xml
- android/app/src/main/res/layout/notification_live_navigation_expanded.xml
- android/app/src/main/res/drawable/bg_navigation_arrow_bubble.xml
- LIVE_NAV_NOTIFICATION_RESPONSIVE_PROGRESS_FIX_REPORT.md

## Not touched

- Gradle files
- Mappls auth files
- Mappls service files
- Smart map service files
- map rendering configuration
- Mappls plugin/native config
