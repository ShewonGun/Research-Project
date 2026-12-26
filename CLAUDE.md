# AquaFlow: project notes for Claude Code

Read this first. It carries the context from earlier sessions.

## What this is

AquaFlow is a smart water-meter system for Sri Lankan households under intermittent supply. It is component C1
("Smart Water Monitoring & Leak Detection") of the team research project J26-SE-318, "Intelligent IoT Ecosystem
for Water Management under Intermittent Supply". The other components (built by teammates, not in this repo) are
C2 fraud / non-revenue water, C3 water-security digital twin and C4 contamination risk.

An ESP32 with a YF-S201 flow sensor, a solenoid valve and a pump (a physical test "loop", pump about 3.5 L/min)
posts a reading about every 6 s to a Node.js backend (MongoDB). A Python service runs two models: leak/burst
detection and a 7-day usage forecast. A React web app serves households and admins.

## Layout

| Folder | What |
|---|---|
| `firmware/` | ESP32 code (`src/main.cpp`); Wi-Fi, device ID and server URL in `include/secrets.h` (git-ignored) |
| `backend/` | Express + MongoDB API, Socket.IO, billing, alerts, AI sweep; tests in `backend/tests` |
| `frontend/` | React (Vite) app: household pages under `/app`, admin console under `/dashboard` |
| `edge-ai/service/` | FastAPI model service (`app.py`), port 8001: `/score`, `/forecast`, `/health` |
| `edge-ai/leak_detection/` | Leak model code (`leakdetect.py` is shared by training and the service) and results |
| `edge-ai/usage_forecast/` | Forecast training, monthly NWSDB study, results |
| `edge-ai/data/` | Data generators (SIMDEUM households, loop household) and the anonymised NWSDB extract |
| `edge-ai/colab/` | Two notebooks that retrain both models from scratch |

## How a reading flows (short)

1. Firmware posts `{deviceId, flowRate, volume}` to `POST /api/readings` → `ingestReading()` in
   `backend/controllers/readingController.js`: stores the reading, charges it (prepaid `enforceQuota()` /
   postpaid `accruePostpaid()`), runs the rule detector (`utils/leakDetection.js`, 30 L/min, mains scale only),
   pushes it live, and replies with the effective valve state.
2. Every 60 s `utils/modelLeakDetection.js` sends each online device's last 12 h of readings to the model service
   and raises / escalates / clears AI alerts (`source: "model"`). Optional valve actions via `.env`.
3. Alerts: `controllers/alertController.js` (list, explain, acknowledge, feedback "It was me" / "Yes, a leak",
   resolve). `setValve()` in `controllers/deviceController.js` has a safety lock: supply can't reopen while a
   leak alert is open; `utils/leakLock.js` stops billing events from reopening it too.
4. Billing: NWSDB domestic tariff in `models/Tariff.js`, priced by `utils/computeBill.js` (rising blocks, 30-day
   pro-rating, nearest-whole-unit rule). Postpaid cycles close on admin "Run billing" (`utils/postpaid.js`).
5. Forecast: `controllers/forecastController.js` → service `/forecast`; `utils/usageForecast.js` turns it into a
   prepaid run-out date or a postpaid predicted bill; goals in `controllers/goalController.js`.

## Running it locally (Windows / PowerShell)

```powershell
# 1 model service
cd edge-ai\service; .\.venv\Scripts\Activate.ps1; uvicorn app:app --port 8001
# 2 backend
cd backend; npm run dev
# 3 frontend
cd frontend; npm run dev
```

- `http://localhost:8001/health` should show `forecast_model: true`, `calendar_model: false` and alarms
  `micro_leak [0.9, 10]`, `burst [0.7, 15]`.
- `backend/.env` holds `MONGODB_URI`, `JWT_SECRET`, `LEAK_MODEL_URL=http://localhost:8001`, and optionally
  `MODEL_AUTO_SHUTOFF=true`, `MODEL_LEAK_ACTION=throttle|close|off`, `ALERT_SNOOZE_MIN`,
  `ALERT_RESOLVED_GRACE_MIN`. Never print, paste or commit `.env`.
- MongoDB is on Atlas: "IP that isn't whitelisted" / `ETIMEDOUT ...:27017` means the current IP must be added in
  Atlas → Network Access (or the network blocks port 27017; use a phone hotspot).
- Model files are NOT in git: `edge-ai/leak_detection/results_calibrated_100/leak_model.joblib` and
  `edge-ai/usage_forecast/results_calibrated_100/forecast_model.joblib` (service defaults). They need
  scikit-learn 1.9.1 (numpy 1.26.4, pandas 2.1.4, joblib 1.6.0 on the user's machine). Don't upgrade packages.
- Checks: `cd backend; npm test` (33 tests) and `cd frontend; npx vite build`. There is no ESLint config.

## Demo and data scripts (run from `backend`)

- Live leak demo: `node simulation/streamToA2.js <trickle|cistern|burst|normal> --device ESP32-A2 --minutes 20`
  (add `--no-topup` on ESP32-A3, which has billed history). Writes 2.5 h of history, then streams live.
- Instant check: `node simulation/modelCheckA2.js <scenario> --device ESP32-A2` (`--replace` clears A2's last 4 h;
  never use `--replace` on A3).
- Billed history: `node simulation/seedHistory.js <readings.csv> --device ESP32-A3 --after <last> --until <now> --bill`;
  `node simulation/lastReading.js ESP32-A3` prints the `--after` value.
- Tariff: `node scripts/useNwsdbTariff.js --show`; check against real bills: `node scripts/checkNwsdbTariff.js`.
- ESP32-A1 is the real device: scripts refuse to write test data to it.

## Key results (quote these, they match the repo reports)

- Leak model: gradient boosting, 27 causal per-minute features (continuity 16, level 9, time 2). 6-fold
  cross-validation by household on 100 NWSDB-calibrated simulated households: micro-leaks 400/400, bursts 184/200
  (92%), 0.09 false alarms per household per day; Random Forest 100% / 91% / 0.10, Isolation Forest 85% / 64% /
  0.14, old rules 0 / 0. Held-out loop data (different generator, 189 days): 27/27, 17/18, 0 false alarms.
- A false alarm = an alarm episode overlapping no anomaly (30-min grace after each), counted per episode.
- Calibration: real NWSDB median 593 L/day, original simulation 259, calibrated 600. A model trained on
  uncalibrated data gave 0.82 false alarms/day on realistic houses vs 0.13.
- Daily forecast: MAE 65.5 L/day vs 76.6 (7-day mean) and 95.8 (same day last week); 7-day total error 24.9%
  vs 29.5%; 80% range covers 79.9%. Weather/holiday model is off on purpose (its effects were assumed).
- Monthly study on real NWSDB bills (2,919 bills, 105 households): WAPE 18.2% vs 20.3% for the best simple rule.
- NWSDB tariff reproduces 99.8% of water charges and 100% of service charges within LKR 1 (2,098 bills).

## Rules for this project

- Simulated data must always be described as simulated; never present it as real measurements.
- NWSDB data: anonymised household codes only; the code-to-account key (`edge-ai/data/nwsdb/private/`) is
  git-ignored and must never be committed or shown. Never name treatment plants or schemes (NWSDB approval).
- The repo is public: don't commit model `.joblib` files, generated datasets, `.env`, or presentation material
  with people's photos.
- Don't invent stakeholder or panel feedback.
- Code style: match the surrounding code; JS uses 4-space indent (prettier `--tab-width 4 --print-width 160`).
- Work on a branch and open a pull request into `main`; the user merges.

## Known limitations / open items

- All leak accuracy is on simulated data at loop scale; real labelled leaks are the main missing piece
  (`scripts/exportAlertLabels.js` exports household feedback as labels).
- Goal card's "Today" bar shows the forecast, not actual usage.
- The stream demo script keeps sending flow after the valve closes (press Ctrl+C).
- Firmware drops readings while offline (no store-and-forward).
- The reading endpoint trusts the device ID with no per-device secret.
