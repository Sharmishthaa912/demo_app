# GigCover Mobile

Flutter mobile client for GigCover AI.

## Run Locally

```bash
flutter run --dart-define=API_BASE_URL=http://127.0.0.1:5000
```

For Android device over USB, first run:

```bash
adb reverse tcp:5000 tcp:5000
```

## Run Against Live Backend

```bash
flutter run --dart-define=API_BASE_URL=https://your-app.onrender.com
```

## Production Build

```bash
flutter build apk --dart-define=API_BASE_URL=https://your-app.onrender.com
```

## Notes

1. The app reads backend URL from `API_BASE_URL`
2. If no `dart-define` is passed, it defaults to local development URL
3. Weather, profile, payments, onboarding, and admin-compatible APIs all use the same configured backend base URL
