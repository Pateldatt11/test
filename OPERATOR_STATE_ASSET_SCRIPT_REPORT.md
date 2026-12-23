# Operator / State Asset Matching Script Update

## What this update adds

The app now has a state-aware operator/player asset script in:

```text
lib/shared/utils/station_operator_helper.dart
```

The script decides whether to show a player/operator asset using this logic:

```text
Mappls station name/provider/address/state
        ↓
Detect station state from API state field or address/city text
        ↓
Match operator keyword from Mappls station name/provider/address
        ↓
Check if operator is active for that detected station state
        ↓
Show operator image only if keyword + state match
        ↓
Otherwise show generic EV/CNG/LNG/Hydrogen image
```

## Cross-border behavior

When the user crosses a state border, the matching does not use the user's old state.
It uses the station API data:

- `state`
- `stateName`
- `province`
- `region`
- `placeAddress`
- `formattedAddress`
- `city`

So if Mappls returns a station in another state and the operator is active there, the app will show that operator asset. If the operator is not configured as active in that station state, the app falls back to the generic fuel-type image.

## How to edit active states

Open:

```text
lib/shared/utils/station_operator_helper.dart
```

Find the operator profile:

```dart
StationOperatorProfile(
  key: 'cng_gujarat_gas',
  displayName: 'Gujarat Gas',
  energyType: EnergyType.cng,
  assetPath: 'assets/images/operator_cng_gujarat_gas.png',
  keywords: <String>['gujarat gas', 'ggl cng', 'ggl gas'],
  activeStates: <String>['gujarat', 'dadra and nagar haveli and daman and diu', 'maharashtra'],
),
```

Add or remove states inside `activeStates`.

If `activeStates` is empty, the operator is treated as broad/pan-India and will show wherever Mappls station name/provider matches.

## Files changed

```text
lib/shared/utils/station_operator_helper.dart
lib/services/mappls_service.dart
assets/images/operator_ev_tata_power.png
assets/images/operator_ev_jio_bp.png
assets/images/operator_ev_chargezone.png
assets/images/operator_ev_statiq.png
assets/images/operator_cng_adani_total.png
assets/images/operator_cng_gujarat_gas.png
assets/images/operator_lng_indianoil.png
assets/images/operator_h2_ntpc.png
```

The listed image files were replaced with original generated operator-style images.
