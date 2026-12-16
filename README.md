# urban-mobility-data-explorer

A full-stack dashboard for exploring the official Kaggle NYC Taxi Trip Duration training data. The project includes a streaming cleaning pipeline, SQLite database, Flask API, responsive browser dashboard, and measured technical report draft.

> The competition dataset has 11 fields for timestamps, coordinates, trip duration, passenger count, vendor, and a store-and-forward flag. It does not contain fare, tip, payment, or road-distance fields. Distance and speed in this project are derived estimates.

## Project layout

```text
backend/       Flask API, data loader, report builder
data/          Load and cleaning report
raw/           Original train.zip (ignored by Git)
database/      SQLite database and schema
docs/          Report draft, analysis, team sheet template, video outline
frontend/      HTML, CSS, and JavaScript dashboard
requirements.txt
README.md
```

## Requirements and setup (Windows PowerShell)

Use Python 3.10 or newer. From this folder:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, use `.\.venv\Scripts\python.exe` in place of `python`.

## Load the raw dataset

Place the official Kaggle `train.zip` at `raw\train.zip`, then run:

```powershell
python backend\loader.py raw\train.zip
```

The loader streams the CSV, validates and enriches trip records, and writes `database\mobility.sqlite3`. It records exclusion and suspicious-row counts in `data\load_report.json`. Cleaning excludes malformed records, invalid vendor/passenger values, nonpositive durations, drop-offs before pickups, timestamp/duration disagreements above two seconds, impossible coordinates, and points outside a broad NYC sanity envelope. It retains and flags estimated speeds above 120 km/h, straight-line distances above 100 km, and trips longer than four hours.

Derived fields include pickup hour and weekday, Haversine straight-line distance, and estimated straight-line speed. These do not represent road distance or actual vehicle speed. Reloading the data replaces the trips table contents.

## Run the dashboard

```powershell
python backend\app.py
```

Open <http://127.0.0.1:5000>. Keep the terminal open while using the app. The API endpoints are `/api/summary`, `/api/hourly`, `/api/weekday`, `/api/hotspots`, and `/api/trips`.

The frontend provides date, hour, passenger, and vendor filters; summary metrics; hourly and weekday charts; pickup-grid hotspots; and a paginated trip table. The custom binary min-heap in `backend\app.py` selects top pickup cells in `O(n log k)` time and `O(k)` extra space.

## Rebuild the report draft

After loading the database, run:

```powershell
python backend\build_report.py
```

This regenerates `docs\technical-report-draft.pdf`. Complete the team reflection with your actual experience before submission. Fill the participation sheet with real team names, meetings, and coding contributions, record the required walkthrough, and add its link to this README. Use the official course participation form if required.

## Database and architecture

`database\schema.sql` defines the trip-level table, integrity checks, indexes, and summary rollups. The rollups support fast unfiltered dashboard views; filtered views query trip rows.

```mermaid
flowchart LR
  A[raw/train.zip] --> B[backend/loader.py]
  B --> C[(database/mobility.sqlite3)]
  C <--> D[backend/app.py Flask API]
  D <--> E[frontend HTML CSS JavaScript]
  B --> F[data/load_report.json]
```

## Deliverables and deployment

The source ZIP includes source code, schema, README, and docs. It excludes the large raw archive and generated SQLite database; recreate those locally with the loader. GitHub Pages only serves static files and cannot run the Flask API. To deploy the full app, host the Flask backend and database on a Python-capable service, then configure the frontend to use that API.

### Video walkthrough

Add the team's accessible five-minute video URL here: **[add link]**

