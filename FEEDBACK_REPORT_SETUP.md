# RouteVolt Feedback & Report Setup

This build uses the Flutter `feedback` package plus `share_plus`. It does not need a Wiredash project ID, secret key, dashboard, or external feedback account.

## User-facing screen

The Support screen is intentionally clean for normal users:

1. Help improve RouteVolt hero card.
2. Report with screenshot card.
3. What your report includes card.
4. Manual feedback/report form.
5. Saved reports card.

The screen does not show developer setup labels such as `.env`, project IDs, secrets, or config-copy buttons.

## What works

### Screenshot report

- Opens the in-app screenshot capture and annotation flow.
- Lets the user mark the issue area on the captured screen.
- Saves a local report record.
- Opens the platform share sheet with report text and screenshot when enabled.

### Manual report

- Feedback or issue-report mode.
- Category and priority selection.
- Message field with validation.
- Optional contact field.
- Optional safe diagnostics toggle.
- Save and copy report.

### Support actions

- Email opens with prepared report text when support email is set.
- WhatsApp opens with prepared report text when support number is set.
- Copy report remains available even when support contact is not set.
- Local report drafts can be cleared by the user.

## Required configuration keys

Add these values in `.env` for production builds:

```env
ENABLE_SCREENSHOT_FEEDBACK=true
ENABLE_REPORT_SHARE_SHEET=true

SUPPORT_EMAIL=support@your-domain.com
SUPPORT_REPORT_CC=
SUPPORT_REPORT_BCC=
SUPPORT_PHONE=
SUPPORT_WHATSAPP_NUMBER=919999999999
SUPPORT_REPORT_SUBJECT_PREFIX=RouteVolt Support

APP_ENVIRONMENT=production
APP_BUILD_CHANNEL=release
ENABLE_SUPPORT_EMAIL=true
ENABLE_SUPPORT_WHATSAPP=true
ENABLE_LOCAL_REPORT_DRAFTS=true
ENABLE_REPORT_COPY=true
ENABLE_REPORT_DIAGNOSTICS=true
```

## Manual test

1. Run `flutter pub get`.
2. Open Drawer → Support → Feedback & Report.
3. Confirm no setup/configuration card appears on the screen.
4. Tap Report with screenshot.
5. Annotate screenshot and submit.
6. Confirm share sheet opens and saved report appears.
7. Create a manual report and confirm it saves.
8. Test Copy, Email, WhatsApp, and Clear saved reports.

## Important note

The `feedback` package captures Flutter-rendered UI. Native platform views such as native Mappls map surfaces may appear blank or partial in screenshot captures on some devices. The report text, diagnostics and share flow still work.
