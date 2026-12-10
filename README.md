# FIT2X Native

FIT2X is a native Android fitness app — workouts, steps, diet and streaks in one place. Built in Kotlin with Jetpack Compose.

## What it does

- **Today** — steps, protein, exercises, streak and today's workout at a glance
- **Steps** — step history and charts from Health Connect, with goal setting
- **Week** — weekly workout schedule (Monday–Sunday, editable)
- **Diet** — food logging and protein tracking with an Indian food database
- **Stats** — progress charts and history
- **Settings** — theme switcher, reminders, sign-in, avatar

Other features:

- Google Sign-In (native, via Credential Manager)
- Health Connect step sync with a permission flow
- Offline-first: data lives in Room locally and syncs to Firestore
- 4 themes: Electric (default), Ember, Noir, Earth
- Workout plans for gym and home
- Streak tracking and an avatar system
- Reminders for gym (7:30 AM), lunch (12:15 PM), snack (5 PM) and dinner (8:30 PM)

## Stack

- Kotlin, Jetpack Compose (Material 3), MVVM, StateFlow, coroutines
- Room (local database), Firebase Auth + Firestore (backend)
- Health Connect (steps), WorkManager + AlarmManager (reminders)
- ZXing (barcode decoding), Coil (images)
- Min SDK 26 (Android 8.0), target SDK 35

## Build and run

```sh
# Open in Android Studio (JDK 17) and run on a device or emulator.
# Or from the command line:
./gradlew installDebug
```

The app builds without `google-services.json` — sign-in then shows "Google sign-in isn't configured yet" instead of crashing. To enable Firebase, add your `app/google-services.json` (never commit a real one from another project).

## Status

Current version: **1.0.8** (versionCode 9).

Known issues from the October 2026 code review are tracked in [`BUG_HUNT_REPORT.md`](BUG_HUNT_REPORT.md) — including the notification-permission flow, reminder timing, and the barcode scanner not yet being reachable from the diet UI. The build plan and spec live in [`PROJECT_SPEC.md`](PROJECT_SPEC.md) and [`POLISH_PLAN.md`](POLISH_PLAN.md).
