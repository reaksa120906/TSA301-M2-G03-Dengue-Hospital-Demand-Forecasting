# Project proposal: Dengue Hospital Demand Forecasting in Cambodia

**TSA301_M2, Group G03. A3.1: Problem and data suitability.** Topic registered on 21 December 2026 (Public health), replacing our earlier food waste topic; approval status: pending.

## 1. Forecasting question

**Problem.** Dengue returns to Cambodia every rainy season, and its patients are treated in public hospitals. Demand swings widely: from 1,929 cases in 2021 to 68,532 in 2019. Hospitals that know what to expect in the next few months can prepare instead of reacting.

| Field | Our answer |
| --- | --- |
| Intended user | Hospital managers and provincial health departments |
| Decision | How many beds, nurses, IV fluids and blood products to prepare for dengue in the coming months |
| Target and unit | Monthly reported dengue cases (patients), Cambodia, national; cases per calendar month |
| Time index and frequency | Calendar month (month start); monthly, built from weekly national reports |
| Forecast horizon | 1, 2 and 3 months ahead; a new forecast can be issued each month when the latest weekly reports arrive |

**Why forecasting helps.** Preparing a dengue ward takes weeks: staff rosters, stock orders and bed plans are set a month or more ahead. A 1 to 3 month forecast covers that lead time.

**What makes a forecast actionable.** It must be issued before the month it describes, use only data available at that time, and be more accurate than the simple rule a manager would use anyway (last month's count, or the same month last year). We will report its error in cases, so a manager can judge the margin to plan for.

**Research question.** How accurately can simple exponential smoothing, AR and SARIMA models forecast Cambodia's monthly dengue cases 1 to 3 months ahead, and do they beat naive and seasonal naive baselines?

## 2. Dataset

| Item | Detail |
| --- | --- |
| Source | OpenDengue v1.4, highest temporal resolution extract, Cambodia rows: https://opendengue.github.io/master-repo/data.html |
| Provider | OpenDengue project (Clarke et al.); original counts from the National Dengue Surveillance System (NDCP/CNM/MOH) via WHO Western Pacific |
| Access date | 21 December 2026 |
| Permission | Public download, no login; the OpenDengue paper is CC BY 4.0, and we cite the database as its authors request. National totals only, no personal data |
| Coverage | Weekly, 1 January 2017 to 28 December 2024: 413 of 418 weeks recorded |
| Observations used | 96 monthly values, January 2017 to December 2024 |
| Columns | `calendar_start_date`, `calendar_end_date`, `dengue_total`, `T_res`, `S_res`, `case_definition_standardised`, `UUID` (see `data/README.md`) |

## 3. Data quality and suitability

| Check | Result |
| --- | --- |
| Timestamps | Parsed, in order, no duplicates; every week Sunday to Saturday |
| Gaps | 5 weeks missing (4 at Christmas or New Year, and the last 3 days of 2024): 31 of 2,922 days |
| Values | All whole and non-negative; no week more than 3 times above or below its local median |
| Conversion | Weeks spread over days and summed by month; 2024 total within 0.5% of WHO's own monthly figures |
| History | 6 seasons for training, 1 for validation, 1 for testing; the guide suggests 5+ years for monthly data |

**Treatment.** Missing weeks are filled by log-linear interpolation and flagged; nothing is removed, and gaps are never treated as zero. Data before 2017 is left out because 33 weeks are missing in 2016.

## 4. Evaluation plan (fixed before exploration)

| Period | Dates | Months | Use |
| --- | --- | --- | --- |
| Training | Jan 2017 to Dec 2022 | 72 | Exploration and fitting |
| Validation | Jan to Dec 2023 | 12 | Compare and choose models |
| Test | Jan to Dec 2024 | 12 | Final evaluation, once |

Each forecast uses only months up to its origin (rolling origin). All models forecast the same target months at horizons 1, 2 and 3. Metrics: MAE and RMSE in cases.

## 5. Initial exploration (training data only)

![Monthly dengue cases, training period](../results/figures/01_time_plot_train.png)

- **Season:** peak in July (August in 2020); on average 45% of a year's cases fall in June to August.
- **Epidemic years:** 2019 dwarfs the other years, and 2021 was very low.
- **Variance grows with the level**, so we model log cases.
- **Log cases look stationary:** ADF p = 0.016; KPSS does not reject stationarity (p ≥ 0.10).
- **Strong persistence:** lag-1 autocorrelation 0.94, PACF spike at lag 1; lag 12 is weaker (0.20).

These are preliminary findings to guide model choice, not conclusions.

## 6. Tentative models

| Stage | Model | Why |
| --- | --- | --- |
| Baseline | Naive; seasonal naive (lag 12) | Rules a manager would use anyway |
| A3.2 | Simple exponential smoothing on log cases | Tracks a changing level |
| A3.2 | AR(p) on log cases | Strong lag-1 autocorrelation, PACF spike at lag 1 |
| A3.3 | SARIMA; Holt-Winters | Add the yearly season, after they are taught |

## 7. Decision use and limitations

The forecast is one input for hospital preparedness, not a guarantee or a substitute for weekly surveillance alerts.

- Counts cover cases reported by public facilities; true infections and private-clinic patients are higher.
- The training data holds one large epidemic (2019), so epidemic years will be hard to forecast.
- Monthly values come from weekly reports, so single months can differ by about 10% from official monthly totals.

## 8. Team plan

| Member | Role | A3.1 work |
| --- | --- | --- |
| Phon Rachna Reaksa | Project lead | Topic, registration, submission |
| Him Vuthy | Data lead | Dataset and `data/README.md` |
| Soeun Sereisontik | Analysis lead | Notebook 01 |
| Han Kimheng | Modelling lead | Evaluation plan and split |
| Sek Samdanita | Report lead | Proposal and README |

| Date | Milestone |
| --- | --- |
| 23 Dec 2026 | A3.2: baselines, SES and AR on validation, MAE and RMSE |
| 30 Dec 2026 | A3.3: SARIMA and Holt-Winters, model choice, test evaluation |
| 6 Jan 2027 | A4.1 portfolio, presentation and A4.2 individual defence |

Full roles, decisions and the work log are in `docs/team_contributions.md`.

## References

- Clarke J, Lim A, Gupte P, Pigott DM, van Panhuis WG, Brady OJ. OpenDengue: data from the OpenDengue database. Version 1.4. figshare; 2026. https://doi.org/10.6084/m9.figshare.24259573
- Clarke J, et al. (2024). A global dataset of publicly available dengue case count data. *Scientific Data*, 11, 296. https://doi.org/10.1038/s41597-024-03120-7
- Hyndman RJ, Athanasopoulos G. *Forecasting: Principles and Practice* (3rd ed.). https://otexts.com/fpp3/
