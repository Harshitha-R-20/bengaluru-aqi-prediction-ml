# Methodology and analytical limitations

This portfolio note is based on the supplied 45-page academic Phase I report, the original `AQI.ipynb` notebook, and the dataset schema. It does not represent a rerun of the models.

## Scope
- BTM Layout single-station daily observations, 2021–2025; 1,826 records; 17 candidate features.
- Target is `AQI` in the main Excel worksheet `Merged Data Cleaned`. The `merged_data_cleaned.csv` supplied alongside the workbook has 20 columns and **does not contain the target AQI**. It cannot reproduce the training notebook by itself.
- Models: Linear Regression, Random Forest, XGBoost and SVR; not LightGBM.

## Validation
- Chronological 80:20 holdout, with five expanding-window `TimeSeriesSplit` folds in the training window.
- Preprocessing lives inside pipelines. Metrics from the notebook's initial comparison: XGBoost test RMSE 3.9487, test R² 0.9758; Random Forest test MAE 1.8197.
- An additional later tuning section produces XGBoost CV RMSE 7.6847 but does not update the initial held-out comparison table. A complete final evaluation would re-evaluate that final tuned model once on the untouched test set.

## Interpretation caveats
- Inputs are from the **same date** as the AQI target: this is estimation, not a verified horizon-ahead forecast.
- The AQI target's construction/source must be verified before any claims about predictive independence; 35 recorded AQI values exactly equal the ozone measurement.
- AQI is often calculated from pollutant measurements, potentially making contemporaneous pollutant regressions a reconstruction task.
- This is one monitoring location and one outer test split; no multi-station or operational deployment has been performed.
- Report is collaborative and includes student IDs, signatures/certificate templates and institutional identifiers, so the original PDF is withheld from public release pending consent/review.

## Suggested future extension
To test genuine next-day forecasting, establish a prediction timestamp and a 24-hour target horizon, use only features available before that timestamp, evaluate with rolling-origin backtests, and compare to persistence and climatology baselines.
