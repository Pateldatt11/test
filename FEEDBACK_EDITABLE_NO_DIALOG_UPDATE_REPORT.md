# Feedback Editor Theme + No Dialog Update

## Summary

This update removes the extra RouteVolt confirmation dialog that was added before opening screenshot feedback. The Open button now launches the feedback package editor directly.

The built-in feedback editor is now configured with RouteVolt theme values using `FeedbackThemeData`:

- RouteVolt navy background
- Champagne feedback sheet
- RouteVolt navy active mode highlight
- RouteVolt styled text input and sheet prompt
- RouteVolt draw colors
- Custom text labels for Navigate, Mark issue, prompt text, and submit button

## Files Updated

- `lib/app.dart`
- `lib/features/feedback_report/feedback_report_screen.dart`
- `pubspec.yaml`

## Behavior

`Open` button flow:

```text
Open → BetterFeedback editor → Mark issue → Write issue → Submit/share
```

No custom confirmation dialog is shown.

## Notes

The feedback package editor is theme-editable through `FeedbackThemeData` and text-editable through `FeedbackLocalizations`. Full toolbar layout replacement would require forking the package or building a custom screenshot editor.
