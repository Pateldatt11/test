# Mappls Android Map Render Audit

## Fixed

1. Removed old `MapplsAccountManager` setter calls from `lib/main.dart`:
   - `setMapSDKKey`
   - `setRestAPIKey`
   - `setAtlasClientId`
   - `setAtlasClientSecret`

   These methods are not present in `mappls_gl: ^2.0.5`, so they caused compile errors before the map screen could render.

2. Kept only:
   - `MapplsAccountManager.setRegion('IND')`

3. Confirmed Mappls Android config files are present in both locations:
   - `android/app/app1779776810404i2056454262.a.conf`
   - `android/app/app1779776810404i2056454262.a.olf`
   - `android/app/src/main/assets/app1779776810404i2056454262.a.conf`
   - `android/app/src/main/assets/app1779776810404i2056454262.a.olf`

4. Kept native `MapplsMap` as the real map renderer. No generated image is used for the live map.

5. Made Mappls traffic/camera calls safer:
   - traffic layer is enabled only after style load
   - camera fit/navigation camera calls are ignored if style is not ready
   - early native style timing errors no longer disturb the map screen

## If map is still blank after this

The remaining cause is almost always outside Dart code:

- Mappls config files are not generated for this exact Android package name.
- SHA-256 in Mappls console does not match your debug/release signing certificate.
- Internet is disabled or tile access is blocked.
- The Mappls dashboard project does not have Android map SDK permission enabled.

Current Android applicationId:

```text
com.example.smart_multi_energy_route_finder
```
