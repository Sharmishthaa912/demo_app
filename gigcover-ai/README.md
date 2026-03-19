# GigCover AI

GigCover AI is a full-stack gig worker insurance platform with:
React web frontend, Flutter mobile app, Flask backend APIs, JWT auth, premium/claim flows, weather-risk analysis, and Admin analytics.

## Architecture

1. Frontend web: Vite + React
2. Mobile app: Flutter
3. Backend API: Flask + Gunicorn
4. Database: SQLite with persistent Render Disk support
5. Weather: OpenWeatherMap via `OPENWEATHER_API_KEY`

## Risk Model

1. Active model: `RandomForestRegressor` (scikit-learn)
2. Training code: `backend/ml_model.py` in `train_and_save_model()`
3. Saved artifact: `backend/risk_model.joblib`
4. Model inputs: rainfall, AQI, traffic congestion, zone type, and historical disruptions

## Core Features

1. Signup/Login with Employee and Admin roles
2. Employee onboarding with work profile and location collection
3. Premium calculation based on working hours, shift, platform, and job type
4. Weather-risk detection using GPS coordinates and reverse geocoding
5. Claim eligibility when risk becomes High
6. Weekly premium payments and payment history
7. Admin dashboard with users, policies, claims, events, and filters

## Local Development

### Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Runs on `http://127.0.0.1:5000`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs on `http://localhost:5173`.

### Flutter

```bash
cd gigcover_mobile
flutter run --dart-define=API_BASE_URL=http://127.0.0.1:5000
```

For Android device over USB, use `adb reverse tcp:5000 tcp:5000` first.

## Render Deployment Guide

### 1. Push code to GitHub

Push the `gigcover-ai` project to a GitHub repository.

### 2. Create Render Web Service

1. Open Render dashboard
2. Create `New +` -> `Web Service`
3. Connect GitHub repo
4. Use the included `render.yaml` or configure manually:
   Build command: `pip install -r requirements.txt`
   Start command: `gunicorn app:app --bind 0.0.0.0:$PORT`
5. Set Root Directory to `backend` if not using `render.yaml`

### 3. Add Environment Variables on Render

1. `JWT_SECRET`
2. `OPENWEATHER_API_KEY`
3. `CORS_ORIGINS=*`
4. `DB_PATH=/var/data/gigcover.db`

### 4. Add Persistent Disk

Attach a Render Disk and mount it at `/var/data`.
This keeps SQLite persistent across deploys.

### 5. Test Backend

After deploy, verify:

`https://your-app.onrender.com/`

Expected response:

```json
{
  "service": "GigCover AI backend",
  "status": "ok"
}
```

## Flutter Production Configuration

Build the app against the live backend URL:

```bash
flutter build apk --dart-define=API_BASE_URL=https://your-app.onrender.com
```

Or for local run with live backend:

```bash
flutter run --dart-define=API_BASE_URL=https://your-app.onrender.com
```

## Web Production Configuration

Set:

`VITE_API_BASE_URL=https://your-app.onrender.com`

Then build frontend.

## Key APIs

1. `POST /signup`
2. `POST /login`
3. `POST /onboarding`
4. `POST /weather-risk`
5. `POST /pay-weekly-premium`
6. `POST /create-claim`
7. `GET /dashboard-data`
8. `GET /profile`
9. `PUT /profile`
10. `GET /payment-history`
11. `GET /admin/overview`
12. `POST /admin/events`

## Security and Runtime Notes

1. Use a long random value for `JWT_SECRET`
2. Do not hardcode API keys in source code
3. Use HTTPS Render URL in Flutter production builds
4. SQLite on Render Disk is acceptable for small deployments; PostgreSQL is recommended for higher scale












