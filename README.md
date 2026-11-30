# chronorift
# ChronoRift Arena · RIFT

**Boss-Fight Concurrency & RIFT Review Console** is a single-file web console (`ChronoRift-Arena.html`) for visualizing concurrency issues and lost updates during boss fights, comparing unconditional writes against conditional writes with retries, and drafting RIFT Well-Architected review summaries[span_0](start_span)[span_0](end_span).

## What It Does

* Replays 20 concurrent hits (10 to 50 damage each) from 1000 HP across **Before · v1** (unconditional write simulation) and **After · v2** (conditional write + retry simulation)[span_1](start_span)[span_1](end_span).
* Tracks **Actual HP**, **Expected HP**, **HP drift** (`actual − expected`), **Lost updates**, and **Retries**, with a time-rift range slider to step through individual hits[span_2](start_span)[span_2](end_span).
* Includes an interactive 3D-styled boss rig that reacts to pointer movement, displays incoming hit dots and damage popups, and updates visual status (`IDLE`, `CORRUPTED`, `CONSISTENT`)[span_3](start_span)[span_3](end_span).
* Supports **Demo** mode (built-in browser simulation) and **Live** mode (connects to an API base URL via `POST /hit` and `GET /state/{run_id}`)[span_4](start_span)[span_4](end_span).
* Provides a **RIFT · Well-Architected review helper** with pillar tips, a basic keyword/severity tagger for pasted review reports, and a one-click write-up generator[span_5](start_span)[span_5](end_span).

## Run Locally

1. Download or clone `ChronoRift-Arena.html`[span_6](start_span)[span_6](end_span).
2. Open `ChronoRift-Arena.html` directly in your browser[span_7](start_span)[span_7](end_span).

## Controls and Shortcuts

* **Run both**: `Space`[span_8](start_span)[span_8](end_span)
* **Before only**: `B`[span_9](start_span)[span_9](end_span)
* **After only**: `A`[span_10](start_span)[span_10](end_span)
* **Toggle Light / Dark**: button in the header[span_11](start_span)[span_11](end_span)
* **Demo / Live**: toggle in the controls bar (paste your base API URL when **Live** is active)[span_12](start_span)[span_12](end_span)

## Live API Endpoints

* `POST <api-url>/hit` with JSON body `{ "run_id": "...", "damage": 25 }`[span_13](start_span)[span_13](end_span)
* `GET <api-url>/state/<run_id>` returning JSON with `{ "boss_hp": 750 }`[span_14](start_span)[span_14](end_span)

## Project File

* `ChronoRift-Arena.html` — contains all HTML, CSS, and JavaScript in one file[span_15](start_span)[span_15](end_span).
