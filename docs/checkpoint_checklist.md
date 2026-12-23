# Checkpoint checklist

## A3.1: Problem and data suitability (due 16 Dec 2026; resubmitted after topic change)

- [x] Forecasting question with user, decision, target and unit, frequency and horizon (`docs/project_proposal.md`)
- [x] Source URL, provider, access date, permission, coverage, observation count, columns (`data/README.md`)
- [x] Timestamp checks: parsing, order, duplicates, gaps, frequency, missing values
- [x] Value checks: invalid or unusual values
- [x] History is enough for the horizon and validation (6 training seasons)
- [x] Treatment of missing values described; nothing silently removed or invented
- [x] Validation and test periods reserved before exploring patterns
- [x] Time plot with labelled axes and units; patterns described; ACF and stationarity as supporting evidence
- [x] Roles assigned (`docs/team_contributions.md`)
- [ ] Repository created, all members invited, lecturer given access
- [ ] Meaningful commits by each member
- [ ] Tag `checkpoint-1` and submit the repository link

## A3.2: Baseline and models (due 23 Dec 2026)

- [x] Split dates recorded and explained (notebook 02, section 2)
- [x] Naive and seasonal naive baselines
- [x] Learned models: SES, AR(1), AR(2), ARIMA(1,1,0), SARIMA(1,0,0)(0,1,0,12)
- [x] Same target months and horizons for every model; only data available at each origin
- [x] MAE and RMSE on validation; actual-versus-forecast plots; error explanation
- [x] Model settings and preprocessing recorded; test set not loaded
- [ ] Fill in who did each A3.2 task in `docs/team_contributions.md`
- [ ] Commit, then tag `checkpoint-2`

## A3.3: Validation and evaluation (due 30 Dec 2026)

- [ ] Same origins, horizons and information for all models
- [ ] No future information in preprocessing or tuning
- [ ] SARIMA and Holt-Winters added if justified
- [ ] Model chosen on validation evidence, then one evaluation on the 2024 test year
- [ ] Residual checks and error analysis; limitations
- [ ] `results/model_comparison.csv`; tag `checkpoint-3`

## A4.1 and A4.2: Final portfolio and defence (6 Jan 2027)

- [ ] Final forecast for January to March 2025 with dates, values and units (`results/forecasts.csv`)
- [ ] Clear plots, decision use, limitations and uncertainty
- [ ] Notebooks run in order in a clean environment
- [ ] `docs/presentation.pdf` added
- [ ] Every member can answer the defence questions on page 9 of the guide
