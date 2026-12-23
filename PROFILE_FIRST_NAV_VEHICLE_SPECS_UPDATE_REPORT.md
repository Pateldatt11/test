# Profile-first navigation and vehicle specs update

## What changed

- Replaced the old bottom navigation appearance with a new compact, rounded, glass-style navigation bar.
- Added a persistent user profile service using SharedPreferences.
- Added profile-first app access guard:
  - Splash sends users to Profile if their name is not saved.
  - Protected app routes show the Profile screen until the profile is complete.
  - Profile screen displays: "Please fill the profile first".
- Rebuilt the Profile screen with:
  - Full name field.
  - Optional phone number.
  - Optional city.
  - Saved vehicle specs summary.
  - Add/manage vehicle specs action.
- Home dashboard now greets the saved profile name.
- Vehicle Portfolio now uses the saved profile name in its heading and section labels.
- Vehicle Setup still saves vehicle specs directly into Vehicle Portfolio.
- Vehicle Setup range section now changes based on fuel type:
  - EV shows a real-world EV range message because EV range varies by battery health, speed, AC use, payload, road gradient and driving style.
  - CNG/LNG/Hydrogen use full fuel range guidance.

## Gradle

No Gradle files were changed.
