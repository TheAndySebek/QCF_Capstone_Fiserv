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

## Original data prep inputs

The two Fiserv FSBI exports are not tracked in this repo. Download from
the project Teams channel (GT login required):

[Fiserv Data Files](https://gtvault.sharepoint.com/:f:/s/QCFCapstoneProject/IgBJhMusrtuSR48CSwET4j6fAWIUO6DxhJSeRxZtfM3qBWE?e=EJ1Bui)

Place them in `data/` before running any notebooks:
- `data/Data_Nominal.csv`
- `data/Data_InflationAdjusted.csv`

If you need to re-download from source: https://fsbi.fiservapps.com  
(Get Data → Select specific data (but then select all data types) → Jan 2019 to latest →  
both SA and NSA checked → two downloads, Inflation Adjusted off then on)

Teams from previous cohorts have provided their deliverables.
Their GitHub repos are linked below.

https://github.gatech.edu/kpang30/Fiserv-Team-2

https://github.com/parkeross/Team_3_Fiserv
