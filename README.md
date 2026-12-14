# Fiserv Small Business Index research

**Work on `main`.** Start here for monthly updates, forecasting, strategy research and the Streamlit dashboard. Use [legacy](../../tree/legacy) to inspect past work. Its README maps the five former branches to preserved commits.

## Run the pipeline

From the repository root with Python 3.10 or newer, create an environment with `python -m venv .venv`. Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux.

1. Run `python -m pip install -r requirements.txt`.
2. Put `FRED_API_KEY=your_key_here` in a local `.env` at the root. Get a [FRED key](https://fred.stlouisfed.org/docs/api/api_key.html). Keep it private. The first run needs internet access.
3. Run `jupyter lab`, open [the pipeline](FSBI_Inflation_Trading_Pipeline.ipynb) and run all cells in order. For a shorter first run set `FAST=True`. Use `FAST=False` for reporting.
4. Check for `fsbi.csv` and `meta.json` in `Data/processed/dashboard/`. Run `python -m streamlit run dashboard/app.py` from the root in the same environment.

The dashboard reads generated files. A fresh clone includes the two FSBI exports and needs a notebook run or a complete dashboard bundle. See the [user manual](USER_MANUAL.md) for refresh instructions, output definitions and troubleshooting.

## Update the data

Replace `Data/Non Inflation Adjusted.csv` with the nominal export and rerun the pipeline. Keep the exact filename and capitalization. The optional adjusted export is `Data/Inflation Adjusted.csv`. Both files are tracked, so review changes before committing.

Download from the [Fiserv Data Files](https://gtvault.sharepoint.com/:f:/s/QCFCapstoneProject/IgBJhMusrtuSR48CSwET4j6fAWIUO6DxhJSeRxZtfM3qBWE?e=EJ1Bui) folder (GT login) or [Fiserv](https://fsbi.fiservapps.com). Select all data types, January 2019 through the latest month, with SA and NSA enabled. Download with inflation adjustment off for nominal and on for adjusted.

## Earlier research

The single pipeline notebook handles data preparation, exploratory analysis, forecasting, trading simulations and dashboard exports. Start with the raw Fiserv downloads above. You can skip all historical notebooks.

The [legacy archive](../../tree/legacy) contains the [standalone EDA and trading experiments](../../tree/legacy/eda) and instructions for retrieving earlier versions.

Earlier cohorts shared [Team 2](https://github.gatech.edu/kpang30/Fiserv-Team-2) and [Team 3](https://github.com/parkeross/Team_3_Fiserv).
