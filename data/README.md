# Data availability and schema

The underlying AQI workbook and source data are **not included** because redistribution rights and target provenance are unverified. The supplementary CSV received with the project contains 1,826 daily observations and pollutant/weather variables but **no `AQI` column**; it does not suffice to train the supplied notebook.

The notebook expects a worksheet named `Merged Data Cleaned` containing `Timestamp`, `AQI`, and 17 numeric predictor columns: PM2.5, PM10, NO, NO2, NOx, NH3, SO2, CO, ozone, benzene, toluene, ethylbenzene, MP-xylene, relative humidity, wind speed/direction and solar radiation. Original headers include units and must match the notebook.

Do not present the report's recorded AQI target as independently sourced official AQI until its calculation and source are confirmed.
