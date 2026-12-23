# No Stop Route Mode Update

Updated the route stop selection flow to support three modes:

1. Auto
   - App chooses the best recharge/refuel stop.

2. Manual
   - User opens station selection and chooses a compatible stop.

3. No stops
   - Route timeline is cleared.
   - Best stop is cleared.
   - Map navigation receives no station waypoints.
   - Google Maps handoff receives origin + destination only.
   - Mappls route request uses the direct best route to destination without recharge/refuel waypoints.

Changed files:
- lib/features/result/route_result_screen.dart
- lib/features/route_details/route_details_screen.dart

Not changed:
- Gradle files
- Mappls SDK/auth files
- Android map configuration
- Route drawing logic
- Notification/PiP native code
