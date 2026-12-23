# Splash Depth UI Update

Updated the opening splash screen to a hybrid premium design:

- Added a cinematic full-screen background asset: `assets/images/route_volt_splash_bg.png`
- Rebuilt splash UI in Flutter code instead of using the old card-based splash layout
- Added iPhone-lock-screen-style text depth using layered text shadows
- Reduced `ROUTE VOLT` visual weight so the background image stays clear
- Added smaller fuel labels with icons: EV, CNG, LNG, H2
- Replaced the large loading bar with a tiny minimal animated loading indicator
- Reduced the preparing-route text size
- Kept the profile-first and portfolio-first navigation logic intact
- Android/Gradle files were not modified
