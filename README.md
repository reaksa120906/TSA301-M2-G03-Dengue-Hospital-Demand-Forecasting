# TSA301-M2-G03: Dengue Hospital Demand Forecasting in Cambodia

Forecasting how many dengue patients Cambodia's public health facilities will receive each month, 1 to 3 months ahead, so hospitals can prepare beds, staff and supplies before the rainy-season peak.

**Course:** TSA301_M2, Time Series Analysis, Royal University of Phnom Penh (Lecturer: Mr. Chim Seyha)  
**Current checkpoint:** A3.1, Problem and data suitability (tag `checkpoint-1`)

## Team

| Member | GitHub username | Role |
| --- | --- | --- |
| Phon Rachna Reaksa | (add) | Project lead |
| Him Vuthy | (add) | Data lead |
| Soeun Sereisontik | (add) | Analysis lead |
| Han Kimheng | (add) | Modelling lead |
| Sek Samdanita | samdanita | Report lead |

## Problem

| Item | Value |
| --- | --- |
| Intended user | Hospital managers and provincial health departments |
| Decision | How many beds, staff, IV fluids and blood products to prepare for dengue next month |
| Target | Monthly reported dengue cases (patients), Cambodia, national |
| Unit | Cases per calendar month |
| Frequency | Monthly (converted from weekly reports) |
| Horizon | 1, 2 and 3 months ahead |

## Data and provenance

OpenDengue v1.4 (Clarke et al.), Cambodia rows; original counts from Cambodia's National Dengue Surveillance System (NDCP/CNM/MOH) via WHO Western Pacific. Free download, no login. Details, licence and retrieval steps: [`data/README.md`](data/README.md).

## Method and validation

| Period | Dates | Use |
| --- | --- | --- |
| Training | Jan 2017 to Dec 2022 (72 months) | Exploration and fitting |
| Validation | Jan to Dec 2023 (12 months) | Compare and select models |
| Test | Jan to Dec 2024 (12 months) | Final evaluation, used once |

Models are fitted on log cases. Planned: naive and seasonal naive baselines; simple exponential smoothing and an AR model (A3.2); SARIMA and Holt-Winters after they are taught (A3.3). Rolling-origin forecasts at horizons 1 to 3, scored with MAE and RMSE.

## Results

To be added at A3.2 and A3.3 (`results/model_comparison.csv`, `results/forecasts.csv`). Exploration figures are in `results/figures/`.

## Decision use and limitations

Forecasts are one input for hospital preparedness, not a guarantee. Counts cover cases reported by public facilities only, and the training data contains one large epidemic (2019).

## Repository

| Path | Content |
| --- | --- |
| `docs/project_proposal.md` | Forecasting question, decision, data suitability, team plan |
| `docs/team_contributions.md` | Roles, work completed, evidence links |
| `docs/checkpoint_checklist.md` | What each checkpoint needs and its status |
| `docs/presentation_outline.md` | Plan for the final presentation |
| `data/README.md` | Provenance, permission, schema, frequency, retrieval steps |
| `data/raw/` | Cambodia rows of OpenDengue v1.4, unchanged |
| `data/processed/` | Weekly and monthly series, split dates (made by notebook 01) |
| `notebooks/01_data_exploration.ipynb` | Quality checks, split, exploration |
| `results/figures/` | Figures made by the notebooks |

## Reproduce

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook 01_data_exploration.ipynb   # Run all cells in order
```

Tested with Python 3.13, pandas 3.0, NumPy 2.5, matplotlib 3.11 and statsmodels 0.15.

## References and AI assistance

- Clarke J, Lim A, Gupte P, Pigott DM, van Panhuis WG, Brady OJ. OpenDengue: data from the OpenDengue database. Version 1.4. figshare; 2026. https://doi.org/10.6084/m9.figshare.24259573
- Clarke J, et al. (2024). A global dataset of publicly available dengue case count data. *Scientific Data*, 11, 296. https://doi.org/10.1038/s41597-024-03120-7
- Hyndman RJ, Athanasopoulos G. *Forecasting: Principles and Practice* (3rd ed.). https://otexts.com/fpp3/
- **AI assistance:** Claude (Anthropic) helped find the dataset, draft the documentation and write notebook 01. The team reviewed, ran and checked all code and text, and each member can explain it.
