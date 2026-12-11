# Dumbbell Bulk

Daily dumbbell bulking app: morning session (5 AM) and night session (before bed), 7-day split,
set tracking, rest timer, streaks, bodyweight log and daily reminders.

## Get the APK (no installs needed)
1. Create a free GitHub account and a new empty repository.
2. Upload every file in this folder (keep the `.github` folder).
3. Open the repo, then Actions > Build APK > Run workflow.
4. When it turns green, open the run and download `Dumbbell-Bulk-APK` under Artifacts. Unzip it.
5. Send `app-debug.apk` to your phone, open it and allow "install unknown apps".
6. Open the app, go to Settings, and turn on daily reminders.

## Build locally instead (Android Studio)
    npm install
    npx cap add android
    node scripts/patch-android.js
    npx cap sync android
    npx cap open android      # then Build > Build APK(s)

## Notes
- On Android 14+, allow "Alarms & reminders" for the app in system settings so 5 AM alerts fire on time.
- The app also runs in any phone browser by opening `www/index.html` (reminders need the APK).
