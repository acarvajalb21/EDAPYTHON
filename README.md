# Healthcare Access in Atlántico, Colombia: Dash App and ML Model

*[Versión en español](README.es.md)*

**Question:** among people who reported a health problem in the 30 days before the 2018 census, without hospitalization, who followed a formal route to care, and how well can that be classified from census data?

[![Open the dashboard](https://img.shields.io/badge/Open%20the%20dashboard-Dash-0b3a5c?style=for-the-badge&logo=plotly&logoColor=white)](https://dataviz-salud-atlantico-409319239507.us-east1.run.app/)
[![Read the report](https://img.shields.io/badge/Read%20the%20report-Jupyter%20Book-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://acarvajalb21.github.io/EDAPYTHON/)
[![R version](https://img.shields.io/badge/R%20version-EDAR-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://github.com/acarvajalb21/EDAR)

[![Dash dashboard home screen](assets/readme/dashboard.png)](https://dataviz-salud-atlantico-409319239507.us-east1.run.app/)

<sub>The dashboard starts on demand and may take about 10 seconds to open. Its interface is in Spanish.</sub>

## Key results

- **136,034 people** in the analytic cohort; **28,650 (21.06%)** fell outside the defined formal route. Of these, 1,907 went to their insurer (EPS) and were not treated; 26,743 reported another main action or none.
- The selected gradient boosting model reached **average precision 0.375** on the internal test set, versus 0.211 for the prevalence baseline and 0.339 for version 1 of the model. ROC-AUC: 0.696.
- Two household and census-section context variables account for the gain over version 1. They were adopted under a protocol written before checking validation results.

<p align="center"><img src="dash_salud/informe/figures/comparacion_modelos.png" width="640" alt="Average precision of the four models on validation and test sets"></p>
<p align="center"><sub>Average precision by model on the validation (blue) and test (gold) sets, compared with the prevalence baseline.</sub></p>

## Limits

- The label is **not** a measure of denied care or unmet medical need.
- Discrimination is moderate. The test set had already been used for version 1, so the result is internal, not confirmatory.
- The model has not been validated on later data and should not inform decisions about individuals.

## What is in this repository

| Path | Contents |
|---|---|
| [`dash_salud/`](dash_salud/) | Current Dash app, tests, Dockerfile, Cloud Run scripts |
| [`ml_salud/`](ml_salud/) | Training pipeline, metrics, protocols, and audits |
| [`EDA_...ipynb`](EDA_acceso_salud_Atlantico_CNPV2018.ipynb), [`Modelo_...ipynb`](Modelo_acceso_salud_Atlantico_CNPV2018.ipynb) | Exploratory and model notebooks |
| `docs/` | Published Jupyter Book |
| `dashboard/`, root `Dockerfile` | Previous version of the dashboard, kept for reference |

## Run it

From the repository root, after installing each component's `requirements.txt`:

```bash
python -m ml_salud.pruebas     # model tests
python -m dash_salud.pruebas   # dashboard tests
python -m dash_salud.app       # http://127.0.0.1:8050/
```

The app runs on the aggregated files included here. Retraining requires the four CNPV 2018 files for department 08 from [DANE](https://microdatos.dane.gov.co/catalog/643); individual records are not stored in this repository. Load `.joblib` files only from a source you trust.

## Authors

Joint academic project by Alejandro Carvajal and Mateo Chang, Universidad del Norte.

Data: [DANE, CNPV 2018](https://microdatos.dane.gov.co/catalog/643).
