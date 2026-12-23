# Data

## Provenance

| Item | Detail |
| --- | --- |
| Dataset | OpenDengue, version 1.4: global database of publicly available dengue case counts |
| Provider | OpenDengue project (London School of Hygiene & Tropical Medicine and partners) |
| Original source of Cambodia's counts | National Dengue Surveillance System (NDCP/CNM/MOH), published in WHO Western Pacific dengue situation updates |
| Download page | https://opendengue.github.io/master-repo/data.html |
| File | `Temporal_extract_East_Southeast_Asia_V1_4.zip` (highest temporal resolution), MD5 `c16611ece25cfd8258f314e76a78ff67` |
| Access date | 21 December 2026 (OpenDengue GitHub commit `86c2dbc`, 10 December 2026) |
| Citation | Clarke J, Lim A, Gupte P, Pigott DM, van Panhuis WG, Brady OJ. OpenDengue: data from the OpenDengue database. Version 1.4. figshare; 2026. https://doi.org/10.6084/m9.figshare.24259573 |

## Permission

The data is public: anyone can download it without a login. The OpenDengue paper (Scientific Data, 2024) is published under CC BY 4.0. The pages we checked do not state a separate licence for the data files, so we cite the database as its authors request, keep only the Cambodia rows, and change nothing in them. The counts are national totals, with no personal information.

## Files

| File | Content |
| --- | --- |
| `raw/opendengue_v1_4_cambodia.csv` | All 4,448 Cambodia rows of the file above, unchanged |
| `processed/weekly_cases.csv` | National weekly series, Jan 2017 to Dec 2024; missing weeks filled and flagged |
| `processed/monthly_cases.csv` | Monthly target series (96 months) |
| `processed/split_dates.json` | Last month of training and validation |

Processed files are made by `notebooks/01_data_exploration.ipynb`.

## Schema

`raw/opendengue_v1_4_cambodia.csv` (columns used):

| Column | Type | Meaning |
| --- | --- | --- |
| `calendar_start_date` | date | First day of the period (Sunday for weeks) |
| `calendar_end_date` | date | Last day of the period |
| `dengue_total` | integer | Reported dengue cases, all severities |
| `case_definition_standardised` | text | Case definition (`Total` for the weekly series) |
| `T_res` | text | Time resolution: Week, Month or Year |
| `S_res` | text | Area level: Admin0 = national, Admin1 = province |
| `UUID` | text | Source document of the count |

`processed/monthly_cases.csv`:

| Column | Type | Unit | Meaning |
| --- | --- | --- | --- |
| `month` | date | month start | Calendar month |
| `cases` | integer | cases per month | **Forecasting target** |
| `days_filled` | integer | days | Days in the month that came from an interpolated week |

`processed/weekly_cases.csv`: `week_start` (date), `cases` (cases per week), `filled` (true if interpolated).

## Frequency and coverage

- Source frequency: weekly, Sunday to Saturday, national. We use 1 January 2017 to 28 December 2024: 413 recorded weeks of 418 expected.
- Target frequency: monthly. Each weekly count is spread evenly over its 7 days and the days are summed by calendar month, giving 96 months (January 2017 to December 2024).
- Check: our 2024 total is 19,073 cases against 18,983 in WHO's own monthly figures (0.5% apart); single months differ by about 10% on average, because weeks cross month boundaries.
- Weekly data before 2017 is left out: 33 weeks are missing in mid-2016.

## Missing values and unusual values

| Missing period | Days | Treatment |
| --- | --- | --- |
| Week of 23 Dec 2018 | 7 | Log-linear interpolation, flagged |
| Week of 27 Dec 2020 | 7 | Log-linear interpolation, flagged |
| Weeks of 18 and 25 Dec 2022 | 14 | Log-linear interpolation, flagged |
| 29 to 31 Dec 2024 | 3 | Last weekly rate carried forward, flagged |

That is 31 of 2,922 days. No month is fully missing, and gaps are never treated as zero cases. No count is negative or fractional, and no week is more than 3 times above or below its local median, so nothing is removed. The 2019 values are a real epidemic.

## Retrieval steps

1. Open https://opendengue.github.io/master-repo/data.html.
2. Data Type: **Highest temporal resolution data**; Region: **East & Southeast Asia**; Country: **Cambodia**.
3. Start Date **01/01/2017**, End Date **31/12/2024**, then click **Download Filtered CSV**.
4. Save it as `data/raw/opendengue_v1_4_cambodia.csv`, then run notebook 01. (Our copy keeps all Cambodia rows, 1980 to 2026; the notebook uses only the weekly rows from 2017 and the 2024 monthly rows.)

Alternatively, download `Temporal_extract_East_Southeast_Asia_V1_4.zip` from https://github.com/OpenDengue/master-repo (folder `assets`) and keep the rows where `adm_0_name` is `CAMBODIA`.

## Limits

- Cases reported by public facilities only; true infections and private-clinic patients are higher.
- WHO situation updates may differ slightly from final Ministry of Health figures.
