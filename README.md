# PX4 flight-log lakehouse

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)

**Hundreds of thousands of public drone flight logs, turned into tested tables and self-updating dashboards, on one laptop.**

A local lakehouse, in Docker Compose, built on the public [PX4 Flight Review](https://review.px4.io/browse) logs:
- **Airflow** downloads the daily log index and the flight logs (ULog).
- The data lands in **RustFS** (S3) as **Apache Iceberg** tables, catalogued by **Lakekeeper**.
- **dbt** builds silver and gold layers on **Trino**.
- **dbt Charts** serves dashboards and publishes HTML/PDF reports.

One command starts it (`make up`), 8 containers run it, and every step is visible in a web UI.

**Stack:** Airflow 3 · Apache Iceberg · Lakekeeper · RustFS (S3) · Trino · dbt + Cosmos · dbt Charts · PostgreSQL · Docker Compose

<table>
<tr>
<td width="50%"><img src="presentation/img/charts.jpg" alt="dbt Charts: the PX4 Fleet Overview dashboard"><br><b>dbt Charts</b>: the fleet overview, refreshed after every run</td>
<td width="50%"><img src="presentation/img/airflow.jpg" alt="Airflow: a px4_transform run with every task green"><br><b>Airflow</b>: one <code>px4_transform</code> run, 49 tasks in green</td>
</tr>
<tr>
<td><img src="presentation/img/lakekeeper.jpg" alt="Lakekeeper: preview of a gold table"><br><b>Lakekeeper</b>: the Iceberg catalog, previewing a gold table</td>
<td><img src="presentation/img/trino.jpg" alt="Trino: finished queries from the dashboards"><br><b>Trino</b>: the SQL that dbt and the dashboards run</td>
</tr>
</table>

| As of 2026-11-14 | |
| --- | --- |
| Real flights (simulator logs excluded) | **302,988** |
| Flight hours | **16,731** |
| Distinct vehicles | **27,778** |
| Flights with parsed telemetry (ULog) | **737** (13.9 GB downloaded) |
| Pipeline runs recorded | **99**, 0 rejected records |

**What the dashboards answer** (4 boards, fed by 9 gold marts):
- **Fleet overview:** logs and flight hours by vehicle class and month, and the most used flight controllers.
- **How PX4 vehicles fly:** time spent in each flight mode, multirotor hours by mode, p95 climb rate by class.
- **Reliability signals:** crash-rated logs, PX4-logged errors, the most common warnings, and which PX4 release each log ran.
- **Pipeline health:** recorded runs, index records inserted and ULogs parsed by the pipeline itself.

> Class project: *prototipo con Docker, API y bases de datos* (Docker, an external API, a DBMS and a visualization). Build log and per-phase details: [CLAUDE.md](CLAUDE.md). Decisions: [DECISIONS.md](DECISIONS.md). Class presentation: [PDF](presentation/px4-lakehouse.pdf) · `make slides`.

**Contents:**
[The problem](#the-problem) ·
[The source data](#the-source-data) ·
[Architecture](#architecture) ·
[Data model](#data-model) ·
[Quick start](#quick-start) ·
[Pipeline](#pipeline) ·
[Native features](#native-features-configured-once) ·
[Commands](#common-commands) ·
[Smoke test](#smoke-test) ·
[How it was built](#how-it-was-built-ai-assisted) ·
[Troubleshooting](#troubleshooting) ·
[License](#license)

## The problem

PX4 is the most widely used open-source drone autopilot, and pilots around the world upload their flight logs to a public site, **PX4 Flight Review**. That data could answer real questions: which vehicle types fly most, in which flight modes, on which firmware, and how often they fail. Later, it could train machine-learning models.

Three things stand in the way:
- **Volume:** ~478 thousand logs in total, ~470–590 new ones every day.
- **Heavy files:** each flight is a binary ULog of ~18 MB on average, about **9 GB per day**.
- **Dirty data:**
  - 99.8 % of logs have no wind data (`-1`);
  - durations overflow (up to 1.8e13 s);
  - ~8 % of logs come from simulators;
  - the date is the *upload* date, not the flight date.

The goal of this project:
1. **A descriptive analysis**: what flies, how much, in which modes, on which firmware, and how often it fails, in dashboards that update themselves.
2. **A working, reproducible pipeline**: daily ingestion and clean, modeled, tested data. A base for future work (ML) without starting over.

## The source data

Two endpoints, no authentication:

| Endpoint | Returns |
| --- | --- |
| `GET https://review.px4.io/dbinfo` → 302 → CDN | **One** gzipped JSON (~32 MB) with the **entire** history, one record per log. Regenerated daily; answers **304** when unchanged (ETag). |
| `GET https://cdn.logs.px4.io/<log_id>.ulg` | The binary ULog of one flight: median 6.5 MB, mean 18 MB, up to ~150 MB. |

**The index: one real record** (14 of its 26 fields). The comments mark what the silver layer has to clean:

```jsonc
{
  "log_id": "02f44904-8dc5-436a-8fd5-fed54a3ba429",
  "log_date": "2026-10-17",              // the UPLOAD date, not the flight date
  "mav_type": "Quadrotor",
  "airframe_name": "Generic Quadcopter",
  "airframe_type": "Quadrotor x",        // sometimes a number instead of a name
  "sys_hw": "PX4_FMU_V6C",
  "ver_sw_release": "v1.16.0 255",
  "duration_s": 84,                      // can overflow
  "flight_mode_durations": [[2, 84]],
  "rating": "",                          // empty in ~95 % of logs
  "wind_speed": -1,                      // -1 = no data
  "error_labels": [],
  "vehicle_name": "",                    // empty string instead of null
  "download_url": "https://cdn.logs.px4.io/02f44904-….ulg"
}
```

The daily index is mostly yesterday's file plus a few hundred new logs. Ingestion uses a conditional GET (a 304 downloads nothing), then appends only new or changed records, detected by hash.

**A ULog: anatomy of a real 93-second flight.**

| Section | What it holds | In this flight |
| --- | --- | --- |
| Header | "ULog" signature + boot time | — |
| Definitions | the message formats: which fields each topic carries | 111 formats |
| Info and parameters | hardware and firmware info, every parameter | 16 info items, 856 parameters |
| **Data** | **topics**, each a time series at its own rate: `sensor_combined` 40 Hz, `vehicle_local_position` 9.4 Hz, `vehicle_global_position` and `battery_status` 4.7 Hz, `vehicle_status` 2 Hz | 49 topics |
| Logged messages | the autopilot's console, e.g. `WARNING [commander] Manual control lost` | 54 messages |

The parser averages each second into **one telemetry row per second** (`bronze.telemetry_raw`) and keeps the messages as events (`bronze.log_messages_raw`). Full profiles of the source: [docs/reports/](docs/reports/).

## Architecture

![PX4 lakehouse architecture: PX4 Flight Review → drone_ingest (in Airflow) → RustFS landing and Iceberg bronze → dbt + Cosmos on Trino → dbt Charts, with Lakekeeper and PostgreSQL holding the catalog and state](docs/img/architecture.svg)

1. **Airflow** runs `px4_ingest_daily`, which calls the `drone_ingest` package. It downloads politely (conditional GET, retries with backoff, capped concurrency).
2. The raw files land in **RustFS** (`landing`), untouched. Parsed records become **Iceberg** tables (`bronze`), registered in **Lakekeeper**.
3. When bronze changes, an Airflow **asset** event starts `px4_transform`. There, **dbt** (one Airflow task per model, via Cosmos) builds silver and gold on **Trino**, testing every model.
4. **dbt Charts** serves the boards from gold, and the run publishes HTML/PDF reports to `s3://reports`.

**8 containers:** 6 services and 2 one-shot jobs, all in [infrastructure/docker-compose.yml](infrastructure/docker-compose.yml). `make up` waits until the services are healthy and the jobs have exited 0.

| Container | Image (pinned) | Role | Host port |
| --- | --- | --- | --- |
| `postgres` | `postgres:17.11` | Databases for Airflow and Lakekeeper (one role each) | 5432 |
| `rustfs` | `rustfs/rustfs:1.0.1` | S3 object storage: `landing` (raw API files), `lakehouse` (Iceberg), `reports` | 9000 API, 9001 [console](http://localhost:9001/rustfs/console/) |
| `lakekeeper-migrate` | `lakekeeper/catalog:v0.14.0` | One-shot: creates/upgrades Lakekeeper's tables in Postgres | — |
| `lakekeeper` | `lakekeeper/catalog:v0.14.0` | Iceberg REST catalog + [web UI](http://localhost:8181/ui/) (table previews run DuckDB in the browser) | 8181 |
| `setup` | own Airflow image | One-shot, idempotent ([setup.py](infrastructure/setup/setup.py)): buckets, lifecycle rules, CORS, warehouse with soft delete, namespaces, dbt packages | — |
| `trino` | `trinodb/trino:483` | The SQL engine for dbt, dashboards and you ([UI](http://localhost:8085/ui/)) | 8085 |
| `airflow` | own Airflow image (3.3.2) | All of Airflow (`airflow standalone`): UI/API, scheduler, DAG processor, triggerer ([UI](http://localhost:8080), no login) | 8080 |
| `charts` | own Airflow image | dbt Charts live dashboards ([fleet overview](http://localhost:8088/fleet_overview/)) | 8088 |

- **Start order:** postgres → lakekeeper-migrate → lakekeeper → setup (+ rustfs) → trino → airflow, charts.
- **Network:** the containers share one network, `px4-lakehouse_default`, and reach each other by name (`trino:8080`, `rustfs:9000`).
- **Volumes:** `postgres-data`, `rustfs-data`, `airflow-logs` and `airflow-work`, so data survives `make down`.
- **On demand:** an `aws` CLI container runs only for `make s3` and `make lifecycle`.
- **Access:** every port is bound to `127.0.0.1`. There is no authentication (local toy stack, by design).

## Data model

A **medallion** architecture: each layer has one responsibility and reads only from the layer before it. Row counts as of 2026-11-14:

| Layer | Holds | Rule | Main tables (rows) |
| --- | --- | --- | --- |
| **landing** | Source files exactly as downloaded (RustFS) | Immutable; expires by lifecycle rule | `px4/index/…` (7 days), `px4/ulog/…` (1 day) |
| **bronze** | Raw records as Iceberg tables, with audit columns | Append-only | `logs_index_raw` (328,381), `telemetry_raw` (117,904), `log_messages_raw` (160,392), `rejected_records` (0) |
| **silver** | Cleaned, typed, modeled data (dbt) | Rebuildable from bronze | `fct_flight` (328,341), `fct_mode_segment` (986,144), `fct_telemetry_1min` (2,339), `dim_vehicle` (27,778), `snap_vehicles` (SCD2, 28,041) |
| **gold** | 9 aggregates, one per dashboard need (dbt) | Enforced column contracts | `mart_flights_by_class_month` (138), `mart_vehicle_utilization` (27,778), … |

The center of the model is **`fct_flight`, one row per flight**, a star schema:

```mermaid
erDiagram
    dim_vehicle ||--o{ fct_flight : "vehicle_uuid"
    dim_date ||--o{ fct_flight : "uploaded_date"
    fct_flight ||--o{ fct_mode_segment : "log_id"
    dim_flight_mode ||--o{ fct_mode_segment : "mode_id"
    fct_flight ||--o{ fct_telemetry_1min : "log_id"

    fct_flight {
        varchar log_id PK
        date uploaded_date
        varchar vehicle_uuid FK
        varchar vehicle_class
        boolean is_simulation
        bigint duration_s
        boolean is_crash
        double max_alt_amsl_m
        double battery_pct_per_min
    }
    dim_vehicle {
        varchar vehicle_uuid PK
        varchar sys_hw
        varchar airframe_name
        varchar fw_major_minor
    }
    fct_mode_segment {
        varchar log_id FK
        integer mode_id FK
        bigint segment_s
    }
    dim_flight_mode {
        integer mode_id PK
        varchar mode_name
    }
    fct_telemetry_1min {
        varchar log_id FK
        integer minute_of_log
        double avg_alt_m
    }
    dim_date {
        date date_day PK
    }
```

- **Grain is explicit and tested:** `log_id` is unique and not null in `fct_flight`.
- **Cleaning happens once, in silver:** `-1` → null, impossible durations → null, `log_date` → `uploaded_date`.
- **Vehicle history is kept with SCD2:** a change of airframe or firmware becomes a new version.
- **Gold excludes simulator logs** and has contracts, so a change that would break a dashboard fails before it's published.
- **52 tests run on every build:** if one fails, nothing reaches gold.

## Quick start

Requirements:
- Docker Desktop with **≥ 8 GB RAM** and **≥ 20 GB disk** (Settings → Resources).
- `make`.
- Internet access for the PX4 API.
- `uv`, optional: only for the host-side unit tests.

```bash
make env      # .env with random secrets (never commit it)
make up       # builds the Airflow image (~5 min the first time, cached after), then waits until everything is healthy
```

**Learning the project?** `make course` opens a hands-on course ([course/index.html](course/index.html)): 16 lessons, from the big picture to operations, each with UI tours, commands, exercises, break-and-fix labs and quizzes.

`make portal` opens a start page with every UI in one place ([infrastructure/portal.html](infrastructure/portal.html)), and shows which ones are reachable.

Then open http://localhost:8080. All DAGs start **paused**, so nothing downloads until you choose:

1. **Set a download cap first.** `PX4_MAX_ULOGS_PER_RUN` in `.env` (e.g. `25`), then `make up`. Empty means every log of the day (~500 files, ~9 GB, D-004).
2. **Unpause `px4_transform`.** It runs by itself whenever bronze gets new data.
3. **Unpause `px4_ingest_daily`, or trigger it with `{"max_ulogs": 20}`.** Unpausing immediately runs the latest missed 02:00 slot. Any other upload day: `{"day": "2026-10-10", "max_ulogs": 20}`.

About 3 minutes later, the boards at http://localhost:8088 show the new data, and `s3://reports/<day>/` holds the HTML/PDF reports.

## Pipeline

| DAG | When | What |
| --- | --- | --- |
| `px4_ingest_daily` | 02:00 America/Hermosillo | Conditional GET of the index (a 304 skips the load) → diff-load new/changed records into `bronze.logs_index_raw` → fetch + parse one upload day's ULogs (yesterday, or the `day` param) into `bronze.telemetry_raw` / `bronze.log_messages_raw` |
| `px4_transform` | when a bronze asset updates | `source freshness` → seeds → silver models (each = run + test task) → gold marts (enforced contracts) → docs → dashboard check → HTML/PDF render → upload to `s3://reports` |
| `px4_maintenance` | Sundays 03:00 | `optimize`, `expire_snapshots(7d)` and `remove_orphan_files(7d)` on every Iceberg table |

## Native features, configured once

The `setup` job configures what a person would otherwise set by hand in each tool, so no DAG has to do it:

| Feature | Tool | Replaces | See it |
| --- | --- | --- | --- |
| **Lifecycle rules:** `landing/px4/ulog/` expires after 1 day, `landing/px4/index/` after 7, `reports/` after 30 | RustFS | a purge task and snapshot pruning in our code | `make lifecycle` |
| **Soft delete:** a dropped table stays recoverable for 7 days (also after `DROP SCHEMA … CASCADE`) | Lakekeeper | backups | Lakekeeper UI → namespace → **Deleted** → Restore |
| **Table history:** each dbt run replaces gold tables *in place* (`on_table_exists: replace`), so every run is a new Iceberg snapshot of the same table | dbt-trino + Iceberg | drop-and-recreate (history lost every run) | `SELECT * FROM gold."mart_flights_by_class_month$snapshots"`; Lakekeeper UI → table → **Versioning** |

Two more you can turn on by hand, live:
- **Table protection** (Lakekeeper UI → table → Settings → protection): `DROP TABLE` is then refused, also through `DROP SCHEMA … CASCADE`, while dbt's `CREATE OR REPLACE` keeps working.
- **Time travel:** `SELECT … FROM gold.mart_flights_by_class_month FOR VERSION AS OF <snapshot_id>`.

```bash
make trino SQL="DROP TABLE gold.mart_flight_envelope"   # oops
# Lakekeeper UI → px4 → gold → Deleted → Restore; then:
make trino SQL="SELECT count(*) FROM gold.mart_flight_envelope"
```

## Common commands

```bash
make help                      # every target
make ps | make logs S=trino    # status / follow one service's logs
make portal                    # start page: every UI in one place
make course                    # the hands-on course
make slides                    # the class presentation (6 slides, Spanish, live numbers)
make slides-pdf                # export it to presentation/px4-lakehouse.pdf
make trino SQL="SELECT vehicle_class, sum(logs) FROM gold.mart_flights_by_class_month GROUP BY 1"
make airflow ARGS="dags list"
make dbt ARGS="build -s +fct_flight"
make charts-check              # validate + render every dashboard (the publish gate)
make s3 ARGS="ls --recursive s3://reports/"
make lifecycle                 # the RustFS rules that expire old files
make test                      # drone_ingest unit tests (fixtures only, no network)
make down                      # stop, keep data · make reset: stop and DELETE all data
```

## Configuration (`.env`)

| Variable | Default | Meaning |
| --- | --- | --- |
| `PX4_INDEX_START_DATE` | `2025-01-01` | Bronze ignores index records uploaded before this date |
| `PX4_MAX_ULOGS_PER_RUN` | empty (all) | Cap on ULog downloads per run/day; set it on a small disk |
| `*_TAG` | pinned | Image versions (CLAUDE.md section 5) |
| secrets | generated by `make env` | Postgres roles, S3 keys, Lakekeeper encryption key, Airflow Fernet/JWT keys |

## Smoke test

`infrastructure/scripts/smoke_test.sh` checks the whole flow:
- `make up`;
- exactly 8 containers;
- a capped ingestion run (`SMOKE_MAX_ULOGS`, default 20), waiting for every asset-triggered transform run to succeed;
- gold tables are non-empty, silver caught up with bronze, and all 8 reports are in `s3://reports/<day>/`.

It exits 0 when everything works.

**From a clean clone, without touching your stack's data:** `make down` first (your volumes are kept; the ports must be free), then:

```bash
git clone <repo> /tmp/px4-smoke && cd /tmp/px4-smoke
make env && sed -i '' 's/^PX4_MAX_ULOGS_PER_RUN=.*/PX4_MAX_ULOGS_PER_RUN=20/' .env
echo 'COMPOSE_PROJECT_NAME=px4-smoke' >> .env      # separate containers and empty volumes
infrastructure/scripts/smoke_test.sh
docker compose down -v                              # delete only the smoke project's volumes
```

Then `make up` in your checkout. The script refuses to run when `PX4_MAX_ULOGS_PER_RUN` is empty, because unpausing the daily DAG on a fresh database would download a full day.

## How it was built (AI-assisted)

The project was built with **Claude Code** (Anthropic), with access to the repository, the terminal and a browser. The models were Claude Opus 5.5 for the build and Claude Fable 5.2 for the wrap-up. The human decided; the AI investigated, proposed, implemented, tested and documented. Every change went through the same loop:

1. **The plan lives in the repo.** [CLAUDE.md](CLAUDE.md) holds 10 phases, each with a checklist, examples to explore and the findings it produced.
2. **Plan mode.** Before any large change the AI investigates the real source, asks, and proposes. Nothing is touched until the plan is approved.
3. **Act mode.** It implements the phase and **verifies** it: unit tests, real runs, screenshots, and a smoke test from a clean clone.
4. **Decision log.** [DECISIONS.md](DECISIONS.md) holds D-001 to D-010, each as context → decision → consequences.

Short prompts steered it. "Let's use Lakekeeper" changed the catalog (D-007). "…I see that there are 13 containers. That's a lot…" led to Phase 10 and the current 8.

The verification mattered. A smoke test from a clean clone uncovered 5 problems (3 of them real bugs) that the long-running development stack had hidden, and a later review found the containers running stale code. That's why nothing counts as done until it has run.

<details>
<summary>The initial prompt (2026-10-13)</summary>

> "I need you to look at @definition/task.txt which contains a description of the project we are going to design. I already have a proposal at @DESIGN_PROPOSAL.md. Your task is to review task.txt and the DESIGN_PROPOSAL.md, and by actually looking at the source: https://review.px4.io/browse and its script https://github.com/PX4/flight_review/blob/main/app/download_logs.py. I need you to make a plan on how to accomplish this on CLAUDE.md. Each technology or objective introduced will be accompanied by a checklist so I understand what's being introduced plus some cursory examples so I can explore the docker and the evolution, etc."

(Typos corrected. `task.txt` and `DESIGN_PROPOSAL.md` were removed in a later cleanup; they are in git history at `a8425b9`.)
</details>

## Troubleshooting

- **Every port times out:** Docker Desktop may be *paused* (whale menu → Resume).
- **Disk:** raw ULogs are ~9 GB/day. RustFS's lifecycle rule deletes them after a day (its scanner works in the background, not at an exact time). The `MIN_FREE_DISK_GB` guard aborts a download that wouldn't fit, and `PX4_MAX_ULOGS_PER_RUN` caps it. `docker builder prune` reclaims build cache.
- **Lakekeeper UI "Data not readable in the browser":** the in-browser DuckDB reads S3 through `rustfs.localhost:9000`. Chrome and Firefox resolve `*.localhost` by themselves; other browsers need `127.0.0.1 rustfs.localhost` in `/etc/hosts`. The red "Authentication is OFF" banner is expected.
- **A DAG doesn't appear:** `make airflow ARGS="dags list-import-errors"`.
- More gotchas, per phase: the *Findings and gotchas* lists in [CLAUDE.md](CLAUDE.md).

## License

The code in this repository is licensed under [GPL-3.0](LICENSE).
