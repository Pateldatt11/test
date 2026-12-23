# Fast Start + Profile Gate Fix

## What changed

- Reduced splash hold time from 3000ms to 1200ms.
- Firebase initialization now runs in the background because this build does not require Firebase before the first frame.
- SQLite/local database warm-up now runs in the background instead of blocking app start.
- User profile data is cached in memory after first load/save.
- Route profile gate now uses cached profile status, so Home and other main screens do not wait on SharedPreferences again.
- Home screen now opens after profile + vehicle portfolio data are ready, then loads trip history in the background.
- SQLite reads on Home use short timeouts and fail gracefully instead of leaving the user on the loading page.
- Profile screen now requires name, phone number, and city before unlocking the app.
- Profile save no longer waits for the portfolio onboarding flag before navigating to Home.

## Gradle

No Gradle files were changed.
