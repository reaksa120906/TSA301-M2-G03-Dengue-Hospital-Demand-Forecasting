# Team contributions

**Group G03.** Update this log with every task: date, member, task, output and commit link.

## Roles

| Member | GitHub username | Role | Responsibilities |
| --- | --- | --- | --- |
| Phon Rachna Reaksa | reaksa120906 | Project lead | Plan, deadlines, registration, submissions, repository settings |
| Him Vuthy | (add) | Data lead | Source, permission, cleaning, `data/README.md` |
| Soeun Sereisontik | (add) | Analysis lead | Plots, stationarity and ACF checks, interpretation |
| Han Kimheng | hankimheng60-jpg | Modelling lead | Baselines, models, evaluation |
| Sek Samdanita | samdanita | Report lead | Proposal, final report, slides, README |

Everyone reviews at least one other member's work and can explain the whole workflow.

## Agreed decisions

| Date | Decision | Reason |
| --- | --- | --- |
| 21 Dec 2026 | Change topic from school food waste (Finland) to dengue hospital demand (Cambodia) | Cambodian problem, longer history (96 months vs 155 days), monthly planning horizon |
| 21 Dec 2026 | Monthly target, horizons 1 to 3 months | Matches monthly hospital planning; weekly data is converted to months |
| 21 Dec 2026 | Train 2017 to 2022, validate 2023, test 2024 | One full season each for validation and test; test reserved before exploration |
| 21 Dec 2026 | Model log cases | Variance grows with the level |
| 23 Dec 2026 | Main protocol: rolling origin, horizons 1 to 3, on 2023; also report a fixed-origin 12-month forecast | Matches monthly planning; the fixed origin follows the class demo |
| 23 Dec 2026 | Candidates: naive, seasonal naive, SES, AR(1), AR(2), ARIMA(1,1,0), SARIMA(1,0,0)(0,1,0,12) | Methods taught in class; AR(2) from the PACF in notebook 01 |

## Work log

| Date | Member | Task | Output | Commit or PR |
| --- | --- | --- | --- | --- |
| 21 Dec 2026 | Phon Rachna Reaksa | Topic change; registration row G03 updated | Registration sheet | (add) |
| 21 Dec 2026 | Him Vuthy | Found and documented the dataset | `data/README.md`, `data/raw/` | (add) |
| 21 Dec 2026 | Soeun Sereisontik | Quality checks and exploration | `notebooks/01_data_exploration.ipynb` | (add) |
| 21 Dec 2026 | Sek Samdanita | Proposal and README | `docs/project_proposal.md`, `README.md` | (add) |
| 21 Dec 2026 | Han Kimheng | Evaluation plan and split dates | `data/processed/split_dates.json` | (add) |
| 23 Dec 2026 | Han Kimheng | Uploaded files to GitHub | Repository | 6a3c835 |
| 23 Dec 2026 | (assign) | Baselines and rolling-origin evaluation | `notebooks/02_baseline_and_models.ipynb` | (add) |
| 23 Dec 2026 | (assign) | SES, AR, ARIMA and SARIMA candidates | `notebooks/02_baseline_and_models.ipynb` | (add) |
| 23 Dec 2026 | (assign) | Validation table and plots | `results/` | (add) |

Check each row: the member listed must be the one who did the work.

## Next steps (A3.3, due 30 December 2026)

| Task | Owner |
| --- | --- |
| Improve SARIMA (seasonal MA or AR terms) on training data | Han Kimheng |
| Holt-Winters on log cases | Soeun Sereisontik |
| Fix the final model per horizon using validation evidence | Han Kimheng, Him Vuthy |
| One evaluation on the 2024 test year; residual and error analysis | Him Vuthy, Soeun Sereisontik |
| Update README and this log, tag `checkpoint-3` | Phon Rachna Reaksa, Sek Samdanita |
