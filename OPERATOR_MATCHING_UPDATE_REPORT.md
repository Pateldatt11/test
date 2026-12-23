# Operator Matching + Station Branding Update

## What changed

- Added Mappls station-name/operator matching for EV, CNG, LNG and Hydrogen stations.
- Live Mappls station results are now inspected using `placeName`, `placeAddress`, brand/operator fields, and provider text.
- When a known operator/player is found, the app now:
  - normalizes the station name,
  - sets the provider name,
  - shows a matching operator-specific station image,
  - keeps the original Mappls coordinates, eLoc, distance, phone and address data.
- If the station operator is not recognized, the app falls back to a clean generic image for that fuel type.
- Station cards now show the provider/operator label where available.
- Map, result, route details, station details and station finder screens automatically pick the right image through `UiAssetHelper.stationImageForStation()`.

## Files added

- `lib/shared/utils/station_operator_helper.dart`
- 27 operator/fuel station image assets under `assets/images/operator_*.png`

## Main files updated

- `lib/services/mappls_service.dart`
- `lib/shared/utils/ui_asset_helper.dart`
- `lib/features/station_finder/station_finder_screen.dart`
- `lib/features/result/route_result_screen.dart`
- `lib/features/route_details/route_details_screen.dart`

## Operator families covered

EV:
- Tata Power EZ Charge
- Jio-bp Pulse
- ChargeZone
- Statiq
- Ather Grid
- ElectreeFi
- ElectricPe
- BluSmart Charge

CNG:
- Adani Total Gas
- Gujarat Gas
- Indraprastha Gas
- Mahanagar Gas
- Torrent Gas
- IndianOil CNG
- HPCL CNG
- BPCL CNG

LNG:
- IndianOil LNG
- Shell LNG
- Ultra Gas & Energy
- GAIL LNG

Hydrogen:
- IndianOil Hydrogen
- NTPC Green Hydrogen
- Air Products Hydrogen

## Behavior

Example:

If Mappls returns a station name like:

```text
Tata Power EZ Charge EV Charging Station
```

The app uses:

```text
Provider: Tata Power EZ Charge
Image: assets/images/operator_ev_tata_power.png
```

If Mappls returns:

```text
Gujarat Gas CNG Pump
```

The app uses:

```text
Provider: Gujarat Gas
Image: assets/images/operator_cng_gujarat_gas.png
```

## Notes

- This update does not hardcode fake station locations.
- Actual station results still come from Mappls live POI/search responses.
- The matching layer only improves naming and images after Mappls returns a station.
- If Mappls does not provide a recognizable operator name, the app keeps a generic fuel-type image.
