# Quantum-Readiness Risk Score for Bank Cryptographic Assets

A Streamlit application for reviewing bank cryptographic asset inventories, calculating project-defined quantum-risk scores, grouping assets into migration phases, and exploring PQC replacement mappings. The repository includes sample CSV data, Python and SAS scoring implementations, interactive dashboard pages, and PDF/PowerPoint report exporters.

> **Modeling note:** Risk scores and years-to-break values are outputs or inputs of the models in this repository. They are planning estimates, not a prediction of when a cryptographically relevant quantum computer will be available or a substitute for a cryptographic assessment.

## Table of contents

- [Project overview](#project-overview)
- [Features](#features)
- [Architecture](#architecture)
- [Risk scoring and migration phases](#risk-scoring-and-migration-phases)
- [Repository layout](#repository-layout)
- [Data](#data)
- [Getting started](#getting-started)
- [Configuration and integrations](#configuration-and-integrations)
- [Tests](#tests)
- [Current implementation notes](#current-implementation-notes)

## Project overview

The application presents a sample or uploaded inventory of cryptographic assets used in banking-related categories such as Card Network, SWIFT, and Internal PKI. Users can inspect the inventory, calculate risk scores, review risk and migration views, and export reports.

## Features

- **Asset inventory:** Load a CSV inventory, search and filter assets, register an asset manually, and run the scoring pipeline.
- **Risk heatmap:** View asset counts by system category and risk band, with category and band filters.
- **Migration roadmap:** Review a phase timeline and filter phase-grouped asset cards.
- **Scenario simulator:** Recalculate scores in memory for Slow, Expected, and Fast quantum-progress scenarios and a migration-cost multiplier. The baseline inventory is not modified by the simulation.
- **Asset detail:** Inspect a selected asset's metadata, risk score, risk attribution visualization, and mapped PQC target.
- **Report exports:** Download PDF and PowerPoint summaries from the home page.
- **Scoring engines:** Python scoring is available locally; the connector can attempt SAS Viya scoring when configured and uses the Python scoring implementation as its fallback.

## Architecture

```text
CSV sample / CSV upload / manual entry
                 |
                 v
       Streamlit session-state inventory
                 |
        Asset Inventory scoring action
                 |
                 v
          SAS/Python connector
          /                 \
 configured SAS Viya       Python scoring
          \                 /
                 |
                 v
  Heatmap / Roadmap / Simulator / Detail
                 |
          PDF and PPTX exports
```

| Area | Responsibility |
| --- | --- |
| `app/main.py` | Home page, initial sample inventory, summary metrics, and report download buttons. |
| `app/pages/` | Streamlit pages for inventory, risk heatmap, migration roadmap, scenario simulation, and asset details. |
| `app/logic/scoring.py` | Python risk calculation, migration phase assignment, and PQC target resolution. |
| `app/logic/years_to_break_model.py` | Algorithm/key-size lookup and fallback estimates for years to break. |
| `app/logic/sas_connector.py` | SAS Viya scoring attempt and local Python fallback. |
| `app/logic/roles.py` | Role names and the UI feature permissions used by the inventory page. |
| `app/components/` | Heatmap, roadmap timeline, and PDF/PPTX export helpers. |
| `app/db/supabase_client.py` | Supabase client and `crypto_assets` fetch/upsert helper functions. |
| `sas/` | SAS programs for risk scoring and migration roadmap phasing. |
| `data/` | Sample inventories, PQC mapping CSV, and sample-data generator. |
| `tests/` | Pytest checks for scoring and years-to-break estimation. |

## Risk scoring and migration phases

The Python scoring implementation calculates:

```text
raw_risk = sensitivity_weight * (1 / max(estimated_years_to_break, 0.25))
            * clamp(migration_cost_score, 1, 10)
risk_score = clamp((raw_risk / 80) * 100, 0, 100)
```

Sensitivity weights are `Critical = 4`, `High = 3`, `Medium = 2`, and `Low = 1`. The resulting score is rounded to one decimal place.

| Risk score | Migration phase |
| --- | --- |
| 70 or higher | Phase 1 |
| 40 to less than 70 | Phase 2 |
| Below 40 | Phase 3 |

The heatmap uses separate risk-band thresholds: Critical at 75 or higher, High at 50 to less than 75, Medium at 25 to less than 50, and Low below 25.

`estimate_years_to_break()` is a separate helper with lookup values and fallback behavior for supported and other algorithm/key-size inputs. The inventory scoring function consumes the `estimated_years_to_break` value in each asset row; it does not automatically call that estimator.

## Repository layout

```text
.
|-- app/
|   |-- assets/
|   |-- components/
|   |-- db/
|   |-- logic/
|   |-- pages/
|   `-- main.py
|-- data/
|   |-- aurelia_bank_crypto_assets_100.csv
|   |-- generate_sample_assets.py
|   |-- nist_pqc_mapping.csv
|   `-- sample_assets.csv
|-- sas/
|   |-- risk_score_engine.sas
|   `-- roadmap_phasing.sas
|-- tests/
|   |-- test_scoring.py
|   `-- test_years_to_break_model.py
|-- .env.example
|-- .gitignore
|-- requirements.txt
`-- .streamlit/
    `-- config.toml
```

## Data

On startup, the home page loads `data/sample_assets.csv` into Streamlit session state when that file is present. The inventory page also supports CSV upload and manual asset registration. The uploaded file must include these columns:

```text
asset_id
asset_name
system_category
algorithm
key_size_bits
data_sensitivity
estimated_years_to_break
migration_cost_score
risk_score
migration_phase
recommended_pqc_algorithm
```

Optional timestamp columns in the sample data are `created_at` and `updated_at`. The inventory page validates `system_category` against `Card Network`, `SWIFT`, and `Internal PKI`, and `data_sensitivity` against `Low`, `Medium`, `High`, and `Critical`.

`data/nist_pqc_mapping.csv` contains the legacy-algorithm-to-recommended-target mapping used by the Python scoring helper, with reference and notes columns. `data/generate_sample_assets.py` generates synthetic sample records and writes to `data/sample_assets.csv` by default.

## Getting started

The project dependencies are listed in `requirements.txt`. From the repository root, create and activate a virtual environment, install dependencies, and start the Streamlit app:

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
streamlit run app/main.py
```

**macOS / Linux**

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
streamlit run app/main.py
```

Streamlit prints the local URL after the server starts.

## Configuration and integrations

`.env.example` lists the environment variable names used by the optional integrations. For local configuration, copy it to `.env` and replace placeholders with your own values:

```text
SUPABASE_URL
SUPABASE_KEY
SAS_HOST
SAS_USER
SAS_PASSWORD
```

- **SAS Viya:** The scoring connector checks for SAS host, user, and password values before attempting a `saspy` session configured with `cfgname='viya'`. If SAS scoring cannot be completed, it returns scores from the Python implementation. A working SASPy/Viya configuration is required for the remote path.
- **Supabase:** `app/db/supabase_client.py` reads `SUPABASE_URL` and `SUPABASE_KEY` from Streamlit secrets or environment variables and provides fetch/upsert helpers for a `crypto_assets` table. The current Streamlit inventory workflow uses session state and does not call these helpers to persist inventory changes.

Do not commit real credentials or secret keys.

## Tests

Run the test suite from the repository root:

```bash
python -m pytest -q
```

The tests cover risk-score bounds and sample-inventory scoring, a high-risk benchmark asset, years-to-break lookup and interpolation behavior, and invalid estimator inputs.

## Current implementation notes

- The selected role on the Asset Inventory page controls UI actions and whether technical algorithm/key-size columns are displayed. The repository does not implement user login or identity verification; this role switcher should not be treated as an authentication or security boundary.
- Uploaded and manually registered assets are held in Streamlit session state. The repository's Supabase helper is not wired into that workflow.
- SAS programs are provided in `sas/`; executing the optional remote path also depends on SASPy/Viya configuration outside this repository.
