# AetherScale — Intelligent Predictive Auto-Scaling & Resource Optimization Framework

**Final-Year Engineering Project**  
*An Intelligent Predictive Auto-Scaling and Resource Optimization Framework for Cloud Applications Using Machine Learning*

---

## Architecture Overview

- **Frontend:** React 19, Vite, Tailwind CSS v4, Recharts, Lucide React, Axios, React Router DOM
- **Backend:** Python Flask, REST APIs, Flask-JWT-Extended (JWT Authentication), Flask-SQLAlchemy
- **Database:** MySQL (`cloud_optimization_db`) with SQLAlchemy/PyMySQL, relational telemetry/history tables, `system_logs`, and `system_settings`
- **Machine Learning:** Python, Pandas, NumPy, Scikit-learn (`RandomForestRegressor`) predicting Traffic (`req/min`), CPU Utilization (`%`), and Memory Usage (`%`) with tree-ensemble variance confidence scoring

> **Telemetry Transparency:** Cloud cluster metrics (`resource_metrics`, `traffic_data`, `cost_history`) are clearly marked as **Simulated Cloud Telemetry** (`is_simulated=True`), while optional host hardware metrics use Python `psutil` and are strictly labeled **Local Host Probe (Real)**.

---

## Project Structure

```text
cloud/
├── backend/
│   ├── app.py                   # Flask app factory, MySQL bootstrap & API registration
│   ├── config.py                # Env & MySQL configuration
│   ├── extensions.py            # SQLAlchemy, JWT, CORS instances
│   ├── models.py                # Relational ORM models
│   ├── seed.py                  # Initial demo accounts & simulated telemetry seeder
│   ├── migrate_sqlite_to_mysql.py # Safe copy from the existing SQLite database
│   ├── requirements.txt         # Python dependencies
│   ├── .env.example             # Sample environment variables
│   ├── database/
│   │   └── schema.sql           # Complete MySQL 8 DDL for cloud_optimization_db
│   ├── ml/
│   │   ├── train_model.py       # Dataset generator & Random Forest training script
│   │   └── predictor.py         # Real-time inference, confidence & 12h rolling forecast
│   ├── services/
│   │   ├── simulator.py         # Simulated cloud telemetry tick & psutil host probe
│   │   └── optimizer.py         # Predictive auto-scaling & SKU right-sizing engine
│   ├── routes/                  # Modular Flask Blueprints (auth, dashboard, ml, scaling, etc.)
│   └── tests/
│       └── test_api_and_ml.py   # End-to-end backend & ML integration tests
├── src/
│   ├── api/client.js            # Axios client with JWT interceptor
│   ├── context/                 # AuthContext, ThemeContext (Dark/Light/System), ToastContext
│   ├── components/              # AppLayout (collapsible sidebar + mobile drawer), KPI & Chart cards
│   └── pages/                   # Landing, Login, Register + 13 full dashboard modules
├── index.html
├── package.json
└── vite.config.js               # Vite + Tailwind v4 + /api proxy to Flask (:5000)
```

---

## 1. MySQL Database Setup (`cloud_optimization_db`)

1. Install **MySQL Server 8.0+** and start the Windows service (typically `MySQL84`) on `localhost:3306`. MySQL Workbench alone is only a client and does not provide the server.
2. Create the schema manually if preferred (Flask also creates the database and missing tables at startup; the MySQL account needs `CREATE DATABASE` and table privileges):
   ```sql
   mysql -u root -p < backend/database/schema.sql
   ```
3. Configure `backend/.env` by copying `backend/.env.example`. Set a local secret/password; do not commit `.env`:
   ```env
   DB_BACKEND=mysql
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=your_local_mysql_password
   DB_NAME=cloud_optimization_db
   JWT_SECRET_KEY=replace-with-a-strong-secret
   ```
   MySQL is the default and there is no automatic SQLite fallback. For local-only development without MySQL, explicitly set `DB_BACKEND=sqlite`; this uses `backend/cloud_optimization_dev.db`. Tests use an in-memory SQLite database.

### Preserve and migrate the existing SQLite data

The existing `backend/cloud_optimization_dev.db` is populated. The migration script copies its tables into an **empty** MySQL database, verifies row counts in a transaction, and never modifies or deletes the SQLite source. Stop the Flask server first. Configure MySQL as above, then run:

```powershell
python backend\migrate_sqlite_to_mysql.py
```

If the destination has any rows, the script stops without copying; back up both databases and choose an empty destination before retrying. It preserves the source and IDs. SQLite-only records should be reviewed before manually merging into a populated MySQL database.

The dashboard reports the active database engine, name, live connection state, and timestamp of the last successful database-backed overview request. `GET /api/health` performs `SELECT 1`; it does not report connected when that query fails.

---

## 2. ML Model Training Command

Install Python dependencies (if any are missing) and train the 3 Scikit-learn Random Forest Regression models:

```bash
pip install -r backend/requirements.txt
python backend/ml/train_model.py
```

This generates `backend/ml/data/cloud_workload_dataset.csv`, trains the Traffic, CPU, and Memory Random Forest models, evaluates R² / MAE / RMSE / MAPE on a held-out 20% test split, and saves `backend/ml/artifacts/rf_models.joblib` and `model_metrics.json`.

---

## 3. Backend Startup Command

```bash
cd backend
python app.py
```

Flask starts on **`http://127.0.0.1:5000`**. Verify health at `http://127.0.0.1:5000/api/health`.

---

## 4. Frontend Startup Command

From the project root (`cloud/`):

```bash
npm run dev
```

Vite starts on **`http://localhost:5173`** and automatically proxies `/api/*` requests to `http://127.0.0.1:5000`.

---

## 5. Demo Accounts (Seeded Automatically)

| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@aetherscale.io` | `Admin@1234` |
| Engineer | `engineer@aetherscale.io` | `Cloud@1234` |

---

## 6. Running Automated Tests

```bash
python backend/tests/test_api_and_ml.py
npm run build
npm run lint
```
