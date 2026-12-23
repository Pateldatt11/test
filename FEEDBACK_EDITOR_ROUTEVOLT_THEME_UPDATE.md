# Feedback Editor RouteVolt Theme Update

## Purpose
The screenshot feedback editor is now aligned with the existing RouteVolt app palette instead of using a separate-looking feedback theme.

## Updated files
- `lib/app.dart`
- `lib/features/feedback_report/feedback_report_screen.dart`

## Changes
- Removed the custom screenshot confirmation dialog from the Open button flow.
- Open now launches the feedback editor directly.
- Feedback editor uses `AppColors` from the app theme:
  - background: `AppColors.background`
  - feedback sheet: `AppColors.surface`
  - active mode: `AppColors.primary`
  - drag handle: `AppColors.warmTan`
  - text: `AppColors.textPrimary`
- Drawing colors now use the RouteVolt palette:
  - navy
  - steel blue
  - champagne
  - warm tan
  - espresso
  - danger
- Feedback editor labels now use clean RouteVolt wording:
  - Navigate
  - Draw
  - What happened in RouteVolt?
  - Submit report
- Screenshot report button icon now uses the screenshot icon instead of a bug icon.

## Note
The `feedback` package owns the internal toolbar icon shapes. The app can safely control colors, labels, sheet style, and submit behavior without forking the package. Full toolbar icon replacement would require package source changes or a custom screenshot editor.
