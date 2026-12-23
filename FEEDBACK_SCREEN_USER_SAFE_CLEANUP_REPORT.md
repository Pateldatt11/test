# Feedback Screen User-Safe Cleanup Report

## Change summary

The Feedback & Report screen was cleaned so normal users no longer see developer/configuration information.

## Removed from visible UI

- Report configuration card
- `.env` wording
- Copy `.env` button
- Copy status button
- setup/config/debug status chips
- user-visible messages that mention missing `.env` keys

## Added user-facing replacement

A new “What your report includes” card explains the same capabilities in normal language:

- Screenshot capture
- Mark the issue
- Share from phone
- Contact support
- Saved drafts

## Files changed

- `lib/features/feedback_report/feedback_report_screen.dart`
- `FEEDBACK_REPORT_SETUP.md`

## Not changed

- Gradle
- Mappls SDK/auth/config
- Map screen route drawing
- Trip manager database logic
- Notification/PiP native code
