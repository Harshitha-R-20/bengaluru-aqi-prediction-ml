# Bengaluru Air Quality Index Estimation | Machine Learning

**Time-aware comparison of same-day AQI estimation models using pollutant and meteorological measurements from BTM Layout, Bengaluru (2021–2025).**

**Technologies:** Python · pandas · NumPy · scikit-learn · XGBoost · SciPy · Matplotlib · seaborn · Google Colab

> **Important distinction:** The academic project is titled *Machine Learning-Based Air Quality Index (AQI) Prediction and Forecasting in Bangalore*, but the supplied experiment estimates **same-day AQI** using contemporaneous pollutant readings. It does **not** establish operational next-day forecasting performance.

## Research question

How do linear and nonlinear regression models compare when estimating observed AQI from available same-day air-quality and meteorological variables, using a chronological holdout rather than randomly shuffling daily records?

## Dataset and evaluation design

| Property | Value |
|---|---|
| Study station | BTM Layout, Bengaluru, India |
| Coverage | 1 January 2021 – 31 December 2025 |
| Daily observations | **1,826** |
| Candidate predictors | **17** |
| Chronological train / test | **1,460 / 366** (80:20) |
| Training CV | **5-fold expanding-window TimeSeriesSplit** |
| Algorithms | Linear Regression, Random Forest, XGBoost, Support Vector Regression |

The original Excel workbook is not redistributed pending data licensing and AQI-target provenance checks. The supplementary CSV included in the academic materials lacks the **AQI target**, so it cannot independently reproduce the notebook.

## Recorded model performance

**The following are recorded outputs from the supplied Colab notebook and academic report, not results of a fresh independent rerun.**

| Model | Mean CV RMSE | Held-out MAE | Held-out RMSE | Held-out R² |
|---|---:|---:|---:|---:|
| **XGBoost** | **8.4570** | 2.0827 | **3.9487** | **0.9758** |
| Random Forest | 9.2537 | **1.8197** | 4.0285 | 0.9748 |
| SVR (RBF) | 13.7974 | 6.8560 | 7.9708 | 0.9012 |
| Linear Regression | 16.8598 | 10.6868 | 14.6814 | 0.6650 |

XGBoost produced the lowest recorded test RMSE and highest test R², whereas Random Forest had the lowest test MAE. **High R² does not demonstrate future forecasting ability** where the target and predictors describe the same observation date.

[Download the recorded metrics CSV](results/recorded_model_comparison.csv) · [Read methodology and limitations](documentation/METHODOLOGY_AND_LIMITATIONS.md) · [View the Colab notebook](notebooks/AQI_Model_Analysis.ipynb)

## Methodology

1. **Quality review:** Timestamp parsing; missing-value checks; inspection of duplicate timestamps and variable distributions.
2. **EDA:** Monthly, seasonal and annual AQI summaries; descriptive statistics; skewness/kurtosis; correlation analysis.
3. **Feature design:** Pollutant and weather variables as predictors; AQI target. Timestamp orders observations but is not itself a predictor. No lagged/rolling AQI forecasting features in the main comparison.
4. **Time-aware validation:** Older 80% for training and newer 20% as held-out test set. Model preprocessing is placed in scikit-learn pipelines.
5. **Model selection:** Five expanding-window CV folds. RandomizedSearchCV tunes Random Forest, XGBoost and SVR; Linear Regression provides a baseline.
6. **Diagnostics:** Held-out MAE/RMSE/R², actual vs estimated comparisons, residual examination and feature importance.

**Additional tuning note:** A later notebook section reports XGBoost CV RMSE **7.6847** from a separate tuning run, without a corresponding new independent held-out evaluation. It must **not** be combined with the earlier test scores as if they represent the same model evaluation.

## Analytical limitations

- **Same-day estimation rather than verified next-day forecast:** The target and predictors are contemporaneous.
- **Target provenance:** The source and computation of the AQI column have not been independently confirmed. The report notes **35 exact AQI–ozone matches**, which warrant investigation but are not proof of leakage.
- **Potential target reconstruction:** AQI is ordinarily calculated from pollutant concentrations; contemporaneous inputs may reconstruct the index rather than forecast an unknown future outcome.
- **External validity:** Single station and one outer test split; no multi-station validation or deployment.
- **Academic collaboration and permissions:** The college report includes other students' identifying details, so it is excluded from this public package pending review and consent.

## Repository contents

```text
notebooks/
  AQI_Model_Analysis.ipynb
results/
  recorded_model_comparison.csv
documentation/
  METHODOLOGY_AND_LIMITATIONS.md
data/
  README.md
README.md
requirements.txt
.gitignore
```

## Reproduction

1. Install dependencies: `pip install -r requirements.txt`.
2. Obtain authorized data in the source schema. The notebook expects an Excel worksheet **Merged Data Cleaned**, with **Timestamp**, **AQI** and 17 numeric predictor fields.
3. Open `notebooks/AQI_Model_Analysis.ipynb` in Google Colab and provide the Excel workbook.
4. Run the cells in sequence; distinguish the initial held-out model comparison from the later additional hyperparameter search.
5. Compare results with the recorded metrics file. They may differ by library version and environment.

See [Data availability](data/README.md) for the schema and restrictions.

## Future work

Define an explicit next-day prediction horizon, restrict predictors to information known at prediction time, add persistence and climatology baselines, use rolling-origin test windows, and validate AQI target provenance before claiming real forecasting performance.

---

**Project:** Collaborative academic civil/environmental engineering research · **Portfolio documentation:** Harshitha R.
