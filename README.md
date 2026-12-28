# IoT Telemetry NoSQL Dashboard

![Demo of the dashboard: overview, telemetry explorer, aggregation lab and performance pages](docs/demo.gif)

A local Streamlit dashboard for exploring IoT sensor data in MongoDB. It covers CRUD operations, aggregation pipelines, indexing, `explain()` plans and a sharding-status check, all on synthetic data you can generate with one click.

## Features

| Page | What it does |
| --- | --- |
| **Overview** | KPI cards, events by device type, temperature by building, latest readings, and a button that generates 1,000 sample events |
| **Telemetry Explorer** | Filter by device, type and building; export to CSV; insert readings, update device locations and delete events |
| **Aggregation Lab** | Eight ready-made aggregation pipelines, each with an explanation, the pipeline itself, results, and JSON export |
| **Performance & Sharding** | Create and list indexes, run `explain()`, and check whether the connection goes through a `mongos` router |

The aggregation examples use `$group`, `$unwind`, `$lookup`, `$facet`, `$dateTrunc`, `$objectToArray` and more.

## Quick start

You need Python 3.10 or newer and a running MongoDB server (5.0 or newer, because one pipeline uses `$dateTrunc`).

```bash
git clone https://github.com/4kanksh/iot_telemetry_nosql_dashboard.git
cd iot_telemetry_nosql_dashboard
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash; on macOS/Linux use .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the URL Streamlit prints (usually http://localhost:8501), then click **Generate 1,000 sample events** at the bottom of the Overview page.

The app connects to `mongodb://localhost:27017/` by default. To use another server, change the URI in the sidebar. See [RUN.md](RUN.md) for detailed steps and troubleshooting.

## Data model

Everything lives in the `iot_telemetry_lab` database:

- `telemetry_events`: one document per reading. The `readings` field varies by device type (temperature, air quality, energy, vibration, occupancy), which shows off MongoDB's flexible schema.
- `devices`: one document per device, with its type, location and last-seen time.

## Project structure

```text
app.py             Streamlit app: all pages, queries and the sample-data generator
requirements.txt   Python dependencies
RUN.md             Setup and troubleshooting
EXPLANATION.md     How the project works, page by page
SHARDING.md        Notes on setting up a real sharded cluster
```

## Limitations

- The app only checks sharding status; it does not set up a cluster. A standalone MongoDB server is not sharded. See [SHARDING.md](SHARDING.md).
- There is no login, and anyone who can open the app can edit or delete data. Run it locally and don't expose it to the internet.
