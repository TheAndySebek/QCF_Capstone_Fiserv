# Fiserv Small Business Index research

This project tests whether monthly Fiserv Small Business Index (FSBI) sales and transactions improve estimates of U.S. inflation before official releases. It compares forecasts with public benchmarks and evaluates simulated trading strategies.

**Work on `main`.** Start here for monthly updates, forecasting, strategy research and the Streamlit dashboard. Use [legacy](../../tree/legacy) to inspect past work. Its README maps the five former branches to preserved commits.

## Choose a starting point

| Task | Start here |
| --- | --- |
| Review existing results | Follow the setup below, then [open the dashboard](#open-the-dashboard) with a complete export. No FRED key is needed for viewing. |
| Refresh the analysis | Run the single notebook below. It prepares the data, fits models and exports results. |
| Trace a result to the code | Use the [notebook section map](USER_MANUAL.md#processing-and-lineage) and [export definitions](USER_MANUAL.md#dashboard-file-contract). |

## Set up locally

From the repository root with Python 3.13, create an environment with `python -m venv .venv`. Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux.

Install the tested versions with `python -m pip install -r requirements.txt`. Run `python -m pip check` and select this same environment as the notebook kernel. To confirm the kernel version, run `import pandas as pd; print(pd.__version__)` in a scratch cell. Expect `3.1.2`.

## Run the pipeline

1. Confirm the latest month in the nominal CSV. [Update the data](#update-the-data) for a new release.
2. Put `FRED_API_KEY=your_key_here` in a local `.env` at the root. Get a [FRED key](https://fred.stlouisfed.org/docs/api/api_key.html). Keep it private. The first run needs internet access.
3. Run `python -m jupyterlab`, open [the pipeline](FSBI_Inflation_Trading_Pipeline.ipynb) and run all cells in order. For a shorter first run set `FAST=True`. Use `FAST=False` for reporting. Keep `RUN_HOLDOUT=False` for independent evaluation.
4. Check for `fsbi.csv` and `meta.json` in `Data/processed/dashboard/`. Verify section 8 produced the prediction error workbook.

## Open the dashboard

Place the complete export in `Data/processed/dashboard/` or set `FSBI_DASH_DATA` to its absolute directory. In a second terminal at the repository root, activate the same environment and run

```sh
python -m streamlit run dashboard/app.py
```

Open the URL printed by Streamlit, usually [localhost:8501](http://localhost:8501). Start with [the dashboard guide](USER_MANUAL.md#read-the-dashboard).

The dashboard reads generated files. A fresh clone includes the two FSBI exports and needs a notebook run or a complete dashboard bundle. See the [user manual](USER_MANUAL.md) for refresh instructions, output definitions and troubleshooting.

## Update the data

Replace `Data/Non Inflation Adjusted.csv` with the nominal export and rerun the pipeline. Keep the exact filename and capitalization. The optional adjusted export is `Data/Inflation Adjusted.csv`. Both files are tracked, so review changes before committing.

Download from the [Fiserv Data Files](https://gtvault.sharepoint.com/:f:/s/QCFCapstoneProject/IgBJhMusrtuSR48CSwET4j6fAWIUO6DxhJSeRxZtfM3qBWE?e=EJ1Bui) folder (GT login) or [Fiserv](https://fsbi.fiservapps.com). Select all data types, January 2019 through the latest month, with SA and NSA enabled. Download with inflation adjustment off for nominal and on for adjusted.

## What belongs in Git

Commit reviewed code, dependency changes and documentation. Keep credentials, local environments, caches and generated results private. Include changes to tracked CSVs only for an intentional, authorized baseline update. See the [handoff checklist](USER_MANUAL.md#before-you-push).

## Earlier research

The single pipeline notebook handles data preparation, exploratory analysis, forecasting, trading simulations and dashboard exports. Start with the raw Fiserv downloads above. You can skip all historical notebooks.

The [legacy archive](../../tree/legacy) contains the [standalone EDA and trading experiments](../../tree/legacy/eda) and instructions for retrieving earlier versions.

Earlier cohorts shared [Team 2](https://github.gatech.edu/kpang30/Fiserv-Team-2) and [Team 3](https://github.com/parkeross/Team_3_Fiserv).
