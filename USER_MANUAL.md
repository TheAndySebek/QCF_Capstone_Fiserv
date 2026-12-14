# Fiserv Small Business Index research manual

Use `main` for all current work. Follow the [README](README.md) for installation. The [legacy archive](../../tree/legacy) indexes old revisions and includes the historical manual. Use a separate worktree for earlier results because filenames overlap across versions.

## Monthly pipeline

### Setup and monthly refresh

1. From the repository root, using Python 3.10 or newer, create a virtual environment, install `requirements.txt` and launch `jupyter lab` in that environment.
2. Set `FRED_API_KEY` in the environment or root `.env`. For a refresh, replace `Data/Non Inflation Adjusted.csv` with the new nominal Fiserv export. The setup cell also discovers and reports the optional `Data/Inflation Adjusted.csv`. The reviewed pipeline constructs its FSBI features from the nominal file.
3. Optionally provide `Data/fsbi_release_dates.csv` with `month` (YYYY-MM reference month) and `release_date`. This feeds the observation cutoff and event calendar. Missing entries fall back to the sixth of the following month. For missing Yahoo symbols, the price loader can use `Data/prices/<TICKER>.csv` with date and close.
4. Restart the kernel and run `FSBI_Inflation_Trading_Pipeline.ipynb` in order. Use `FAST=True` for a reduced-computation smoke run and `FAST=False` for research reporting. The newest nominal FSBI month drives the live forecast. `RUN_HOLDOUT=False` is the default and keeps selection statistics in the design window before March 2025.
5. Check the forecast month, source coverage, release schedule and exports. Launch `streamlit run dashboard/app.py` from the root. For a custom path set `FSBI_DASH_DATA` or `FSBI_DASH_DIR`, or use the app's data folder setting. Serve or copy the completed dashboard directory together when updating an existing deployment.

### Verify a refresh

Compare the latest month in the nominal CSV with the notebook's reported coverage. Confirm that the dashboard opens and its forecast month matches the run. If the app reports missing data, check section 7 for errors and verify that the selected directory contains both `fsbi.csv` and `meta.json`. If results look stale, check the folder overrides, cache timestamps and any download warnings before interpreting them. Refresh the browser after replacing the whole bundle.

### Processing and lineage

| Notebook section | Inputs → calculations → downstream use |
| --- | --- |
| 0–1, setup and data | Nominal FSBI export → national, sector, subsector, state, population-weighted region and region-sector sales/transactions/ticket features. FRED/ALFRED → inflation first prints, lag history, release schedule and macro features. Cleveland and Kalshi → benchmark estimates. Yahoo/manual prices → trading calendar and return windows. These feed the in-memory integrated feature store. |
| 2 and 4, exploratory and economic tests | FSBI trends, sector/component and region/CPI tests, demand-pull and supply-squeeze measures, activity relationships and a high-inflation flag → model diagnostics, strategy inputs and dashboard research tables. |
| 3, forecasting | Walk-forward fits and feature blocks → out-of-sample predictions, model scores, ablation and anchor tests, feature importance and online model selection. The selected forecasts feed the live cards and inflation-dependent strategies. |
| 5, trading and portfolios | Selected forecasts, benchmark expectations, FSBI signals and event prices → strategy positions, daily paths, per-trade and monthly returns, leaderboard, portfolio allocations and Monte Carlo outputs. |
| 7, dashboard export | In-memory results → `Data/processed/dashboard/`. Streamlit reads this directory independently of the kernel. |
| 8, forecast and trade errors | Forecasts + observed first prints and simulated + realized strategy returns → `Data/processed/prediction_errors/`. These files support offline research review. |

External downloads are cached in `Data/cache/`, including `fred/` pickles and release API JSON, `cleveland_nowcast.json`, `kalshi/` response JSON, `kalshi_ladders_v2_YYYYMM.csv` and `yf/<TICKER>.csv`. The default refresh interval is 12 hours for data using the general freshness rule. Some cache entries have different lifetimes. Failed refreshes can reuse available cached data. Fresh installs require network access to populate dependencies and data. The branch ignores its generated cache and processed directories in Git.

The forecast engine uses expanding history, a minimum 24-month training sample and a March 2020–June 2021 COVID exclusion. First-print inflation is the scoring target. Some missing prior growth values can be estimated for lag inputs. The Kalshi layer builds strike ladders and benchmark medians where markets are available. The trading expectation combines the eve-of-release Kalshi benchmark with a Cleveland fallback. Trading families cover announcement surprises, FSBI inflation regimes, sectors, local banks, small caps and retailers, Kalshi, retail sales, volatility proxies, FX and commodities, TIPS, and credit/rating ETFs. Section 5 reports cost and timing sensitivity, factor-adjusted performance, multiple-testing diagnostics, portfolio performance and simulation-based trade risk.

### Dashboard file contract

All filenames below are relative to `Data/processed/dashboard/`. The app looks for `fsbi.csv` and `meta.json` before loading the bundle. The modification time of `meta.json` is used as the data reload stamp.

| Export | Grain or payload | Use |
| --- | --- | --- |
| `fsbi.csv` | Month × level × entity, with region and sales, transaction and ticket indexes | FSBI explorer and overlays |
| `inflation.csv` | Month × target × model, with MoM forecast/actual, YoY forecast/actual and design/live label | Forecast history, benchmark comparisons and forecast errors in the app |
| `meta.json` | Run timestamp, input file and latest FSBI month, release schedule, current forecasts, strategy specifications and run metadata | Release cards, current estimates and strategy controls |
| `model_scores.csv` | Target × model evaluation | Standalone model comparison |
| `regime.csv` | Month-level demand/supply classification and standardized signals | FSBI regime display |
| `ladder.csv` | Kalshi strike observations | Market benchmark and strike inspection |
| `ablation.csv`, `anchor_test.csv` | Feature-block and benchmark comparison tables | Incremental forecasting evidence |
| `component_tests.csv`, `region_tests.csv` | CPI-component/FSBI pairs and regional tests | Granularity results |
| `feature_importance.csv` | Target × feature × block × importance view | Model interpretation |
| `strategies_monthly.csv`, `strategies_daily.csv`, `strategies_trades.csv` | Date, strategy, return, family. Daily export omits zero returns. Trade rows come from each strategy's per-trade series. | Backtest, return distribution and trade views |
| `leaderboard.csv` | Strategy and family, risk and return metrics, alpha and significance diagnostics where available | Strategy comparisons |
| `signals.csv`, `strategy_signals.csv`, `sector_signals.csv` | Monthly wide common signals, long timing signals by strategy, and long cross-sectional signals by asset | Strategy lab |
| `window_returns.csv` | Month × ticker × named event window with realized return | Strategy lab return reconstruction |
| `econ_national.csv`, `econ_sector_sales.csv`, `econ_state.csv`, `econ_state_map.csv` | FSBI economic tests by target, version or state | Economic evidence panels |
| `fixed_income_grid.csv`, `reversals.csv`, `smallcap_ic.csv` | Fixed-income comparisons, reversal analysis and small-cap information coefficients | Strategy evidence panels |
| `disagreement_tests.csv`, `e7_grid.csv`, `high_inflation.csv` | Inflation disagreement tests, E7 sensitivity and monthly inflation regime flag | Standalone research exports |
| `portfolios.csv`, `portfolios_live.csv`, `maxret_weights.csv` | Monthly combined returns, live performance and current/average optimized weights | Portfolio displays and allocation review |
| `mc_strategy_months.csv`, `mc_overlays.csv`, `mc_deploy_now.csv` | Conditional exports for historical strategy-month simulations, simulation overlays and current risk/return diagnostics | Monte Carlo and risk views |

### Error reports

Section 8 writes `prediction_error_tables.xlsx` and corresponding nonempty CSVs. The workbook and CSV names share the following table names. Excel export uses an available writer such as the installed `openpyxl`.

| Name | Contents |
| --- | --- |
| `README` | Table descriptions |
| `forecast_error_detail` | Target, method and reference month with first-print actual, forecast and MoM error in pp, plus YoY fields |
| `forecast_error_summary` | Target × method × design, holdout or whole period. YoY forecast/actual and MAPE, with MoM metrics such as MAE and RMSE. |
| `trade_error_detail` | Strategy-month predicted and realized returns, signed error, direction and simulation risk diagnostics |
| `trade_error_summary` | Strategy and period summaries of forecast errors and direction, with correlation where coverage permits |

Signed errors here use forecast minus actual. Trade APE is computed only when the absolute realized return is at least 0.25%. The error reports' YoY bridge compounds MoM with prior growth, while the dashboard history export uses lagged index levels from the latest-vintage series. Match the bridge and evaluation sample before comparing YoY values across the two exports.

## Cleveland nowcast experiments

Run from `eda/` with the same environment and root API key. The first notebook reads the shared `../Data/Non Inflation Adjusted.csv`. Paths in the table are relative to `eda/`. Regenerate all outputs in order whenever the nominal input changes.

**Run order** is `01_phase1-2_data_prep_eda.ipynb` → `02_phase3_models.ipynb` → `Research and Trading Implementations.ipynb`.

| Producer | Writes | Consumer and meaning |
| --- | --- | --- |
| Phase 1–2 prep/EDA | `data/processed/integrated_monthly.csv` | Phase 3 and the trading notebook. Contains national FSBI, sector/state breadth, aligned macro levels, FSBI SA log MoM changes, inflation growth, Cleveland nowcast snapshots, release dates, first prints, surprises and YoY bridge inputs. |
| Phase 1–2 prep/EDA | `data/processed/data_dictionary.csv` | Human interpretation of the panel. Includes source and base series, transformation, breadth universe, coverage, monthly aggregation, retrieval timestamp and availability. |
| Phase 3, Track A | `data/processed/runs_a.pkl`, `data/processed/runs_a_yoy.pkl` | Trading notebook reads outright predictions by target and model for MoM and YoY. |
| Phase 3, Track B | `data/processed/runs_b.pkl`, `data/processed/runs_b_yoy.pkl` | Later trading cells load surprise predictions and add the nowcast back to obtain expected inflation. |
| Trading notebook | `data/processed/kalshi_ladder.csv`, `data/processed/kalshi_implied.csv` | Strike-level prices and derived monthly expectations, reloaded by the same notebook. Raw API responses are cached under `data/cache/kalshi/`. |

The prep notebook models headline CPI, core CPI and core PCE. Columns ending in `_nowcast_fsbi` reflect the FSBI cutoff and `_nowcast_final` use later pre-release information. The surprise target is first print minus the corresponding nowcast. The YoY bridge uses separate CPI and core PCE conventions, with CPI based on NSA YoY and the core PCE first-print calculation drawing on vintages. Inspect the bridge inputs before substituting another inflation series.

Phase 3 builds macro features as known at the modeled decision date where vintage data are used. It expands the training window from a minimum of 24 months and compares baseline, sparse linear, tree and time-series models. The design cutoff is March 2025 and the COVID exclusion is March 2020 through June 2021. Trading uses pre-holdout predictions, defaults to `Lasso (wide, ≤5)` for outright CPI and uses `ARIMAX(1,0,1)` in the surprise-contract experiments. The Kalshi build starts in 2022 and its quote rules include a minimum strike count and a spread test. Use `REFRESH_KALSHI` to explicitly rebuild the derived files. Backtests, bootstrap or permutation diagnostics, spread simulations and plots are primarily notebook outputs.

## Sources and date conventions

| Source | Role in this repository |
| --- | --- |
| Fiserv FSBI | Monthly sales and transaction indexes by geography, sector and subsector. The national total is `geo=US, sector=ALL, subsector=ALL`. Ticket indexes generally use `100 × sales index / transaction index`. |
| FRED / ALFRED | CPI, PCE prices, component prices, retail sales, jobs, rates, breakevens and other macro series. Latest observations support descriptive and some market features. Vintage observations and release dates support first-print targets and as-of features. The four-target notebooks map CPI, core CPI, PCE and core PCE to `CPIAUCSL`, `CPILFESL`, `PCEPI` and `PCEPILFE`. |
| Cleveland Fed | Historical monthly inflation nowcast chart JSON. Research notebooks use observations aligned to their FSBI cutoff and, where applicable, a separate last pre-release observation. |
| Kalshi | CPI contract markets and historical candles. Research notebooks infer market expectations from threshold quotes and, in some variants, simulate contract fills and settlement. Coverage depends on month, market, strikes and available quotes. |
| Yahoo Finance | Daily price history via `yfinance` supports event windows and portfolio returns. |

A monthly `date` generally identifies the **economic reference month**, written as a month-start timestamp. FSBI for that month is read in the following month. Keep the FSBI observation date, inflation release date and market entry or exit date separate. The notebooks use day 6 of the following month as an FSBI proxy. The pipeline can substitute supplied publication dates and maps price events to trading sessions.

MoM means month-over-month, YoY means year-over-year, and pp means percentage points. A column containing an index level, a growth rate expressed as a percent, a return stored as a decimal, and contract P&L in dollars can all appear in the same research run. Preserve the file's unit when comparing or joining series.

## Reproducing a research result

Record the branch and commit, source file names and dates, API/cache retrieval vintage, dependency versions, notebook settings, decision date convention, evaluation cutoffs and the exact output or notebook section cited. Keep the tracked baseline inputs separate from any refreshed run. Pre-launch FSBI history predates the first public release on January 9, 2024, so use the since-launch diagnostics when evaluating historical availability. Across branches, check whether inflation uses first prints or revised levels, whether a Kalshi comparator has real quotes or a fallback, and whether a backtest reports decimal asset returns or dollar contract P&L. Availability and missingness can change the overlap sample even when two tables name the same target and model.
