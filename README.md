# NYC Mobility Atlas

A local full-stack dashboard for exploring the official Kaggle **New York City Taxi Trip Duration** training data. It includes a streaming cleaning/enrichment pipeline, a normalized SQLite table with indexes, a Flask JSON API, and a responsive browser dashboard.

> The linked competition dataset has 11 fields: trip/vendor IDs, pickup and drop-off timestamps, passenger count, pickup/drop-off coordinates, a store-and-forward flag, and trip duration. It does not include fare, tip, payment, or road distance. The dashboard derives great-circle distance from coordinates; it is not actual road distance.

## Requirements

- Python 3.10 or newer
- The official Kaggle `train.zip` from the NYC Taxi Trip Duration competition
- Internet access in the browser only if you want the optional Google Fonts; the dashboard charts use local JavaScript and canvas

## Setup on Windows PowerShell

From this folder:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, run the venv Python directly as `.\.venv\Scripts\python.exe` in the commands below.

## Prepare the database

Pass the path to your Kaggle archive. The loader streams the CSV from the ZIP, validates each record, derives features, creates `data/mobility.sqlite3`, and writes an exclusion/suspicion summary to `data/load_report.json`.

```powershell
python loader.py "C:\Users\DELL\Downloads\train.zip"
python build_report.py
```

The cleaning policy excludes malformed records, invalid vendor/passenger values, nonpositive durations, drop-offs before pickups, timestamp/duration disagreements above two seconds, impossible world coordinates, and points outside a deliberately broad NYC sanity envelope. Suspicious estimated speed over 120 km/h, straight-line distance over 100 km, or trip duration over four hours are retained and counted in the load report for review. Reloading replaces the trips table contents.

## Run the application

In one PowerShell window:

```powershell
python app.py
```

Open <http://127.0.0.1:5000>. The API is available at `/api/summary`, `/api/hourly`, `/api/weekday`, `/api/hotspots`, and `/api/trips`. Date range, hour, vendor, and passenger filters are supported. Trip browsing is paginated.

## Project layout

```text
app.py                 Flask API and static dashboard server
loader.py              ZIP/CSV cleaning, feature engineering, SQLite load
schema.sql             Relational table, integrity checks, and indexes
requirements.txt       Python dependency list
static/index.html      Dashboard structure
static/styles.css      Responsive visual design
static/app.js          API interaction, charts, filters, table
docs/report-template.md  Prompts for a team-authored technical report
docs/team-sheet-template.csv  Blank contribution/meeting log
docs/analysis-notes.md  Measured findings from the supplied training data
docs/video-walkthrough-outline.md  Five-minute recording outline
build_report.py         Rebuilds the three-page measured report draft
```

## Cleaning and features

The pipeline parses the timestamps, checks that their elapsed time agrees with the target duration, validates basic domain values, and bounds coordinates to a broad NYC envelope. Each rejected row receives a reason in `load_report.json`. IDs are unique in the database; repeated IDs are ignored and counted. The broad box is a sanity check, not a borough boundary, so inspect the exclusions before making final claims.

Derived fields are pickup hour, pickup weekday (Monday = 0), Haversine straight-line distance in kilometres, and estimated straight-line speed in km/h. The speed is a geometric estimate and must not be described as taxi or road speed.

## Manual algorithm

`app.py` implements a binary min-heap to select the most frequent pickup coordinate grid cells. It stores at most `k` cells, takes `O(n log k)` time for `n` groups, and uses `O(k)` extra space. The implementation does not call a built-in sort, heap, dataframe rank, or frequency counter. The report template asks for pseudocode and a small hand-checkable example.

## Database and architecture

The trips table stores original and derived trip-level data. Indexes support pickup time, hour/weekday, duration, and pickup-coordinate access. Loader-generated summary tables serve the unfiltered dashboard quickly; filtered views query trips directly. The runtime is local and requires no external database service.

```mermaid
flowchart LR
  Z[Official train.zip] --> L[Python cleaning and enrichment]
  L -->|batch inserts| DB[(SQLite trips table and indexes)]
  DB <--> API[Flask JSON API]
  API <--> UI[HTML CSS JavaScript dashboard]
  L --> R[load_report.json]
```

## Team deliverables to finish

Use the actual cleaned dataset and your team's own analysis to complete the report template. Do not invent findings: record each query/algorithm, screenshot, and interpretation after exploring the loaded data. Complete the participation sheet with real names, coding roles, contributions, meetings, and notes. Record your own five-minute walkthrough and put its accessible link in this README before submission. Create a GitHub repository, commit meaningful work as you go, and submit a source ZIP plus the database schema or dump as required by the course.

### Video walkthrough link

Add the team's accessible video URL here: **[add link]**

