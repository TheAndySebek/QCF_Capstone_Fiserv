# Legacy research archive

**Use [main](../../tree/main) for current development and monthly refreshes.** This branch retains the original main files and the history of all five former branches. Browse the archived [EDA and trading notebooks](eda/) here. The [archive manual](USER_MANUAL.md) covers their setup and the historical workflows below. None are prerequisites for main.

| Former branch | Preserved commit | Contents |
| --- | --- | --- |
| main | 6673ddd | Original preparation notebook and manual |
| New-Macro-Data | 958b5cc | Expanded macro panel |
| eda-cleveland-nowcast | d8cc11d | Vintage-aware EDA and models |
| REIT | a0b8164 | Strategy notebooks, papers and earlier dashboard |
| fsbi-pipeline | ee30e44 | Pipeline before consolidation |

From a full clone, inspect any snapshot in a separate directory. Substitute the commit above for the version you need.

```sh
git worktree add --detach ../fiserv-reit a0b8164
```

Keep historical outputs in that directory. The original setup notes below apply to the old main workflow.

## Choose an archive workflow

| Question | Where to look |
| --- | --- |
| How was the original monthly panel built? | [Original prep notebook](01_data_prep.ipynb) and the [historical manual](USER_MANUAL.md#historical-snapshots). This version expects `data/Data_Nominal.csv` and `data/Data_InflationAdjusted.csv`. |
| How did the Cleveland nowcast and trading experiments work? | [Archived EDA sequence](USER_MANUAL.md#cleveland-nowcast-experiments). These copies use `Data/Non Inflation Adjusted.csv`. |
| Where are the ETF prototypes and papers? | Open the REIT revision using the worktree example above. |

Use the [current download instructions](../../blob/main/README.md#update-the-data), then apply the filenames for your chosen revision. Keep each run separate. Commit only intentional archive maintenance here. Leave downloaded inputs, refreshed panels, credentials and generated results out of commits.

Teams from previous cohorts have provided their deliverables.
Their GitHub repos are linked below.

https://github.gatech.edu/kpang30/Fiserv-Team-2

https://github.com/parkeross/Team_3_Fiserv
