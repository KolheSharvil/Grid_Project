# Electricity Demand Forecasting with Uncertainty Intervals

Day-ahead hourly electricity demand forecasts for Spain, using weather and calendar effects, with calibrated 90% prediction intervals so grid planners know how much reserve to hold.

> **Live demo:** _add your Streamlit link here_  |  **Notebook:** [`notebooks/grid_forecasting.ipynb`](notebooks/grid_forecasting.ipynb)

![Forecast with 90% interval](images/forecast_interval.png)
_Replace with your forecast chart (one week of actual vs. forecast with the shaded interval)._

---

## 1. Business Question

A grid operator must match generation to demand every hour. Under-forecasting forces expensive emergency purchases or risks shortages. Over-forecasting wastes fuel and capacity.

**Question this project answers:** _How much electricity will be demanded in each hour of tomorrow, and how uncertain is that estimate?_

A point forecast alone is not enough for planning. The intervals tell planners how much backup capacity to keep ready.

## 2. Key Results

> Fill this table with your own numbers after running the notebook. Do not leave placeholders in the final version.

| Model | MAE (MW) | RMSE (MW) | MASE | 90% Coverage | Avg. Interval Width (MW) |
|---|---|---|---|---|---|
| Seasonal naive (same hour last week) | _ | _ | 1.00 | n/a | n/a |
| Prophet (+ temperature, holidays) | _ | _ | _ | _ | _ |
| LightGBM (point) | _ | _ | _ | n/a | n/a |
| LightGBM (quantile 5%/95%) | _ | _ | _ | _ | _ |
| LightGBM + conformal calibration _(optional)_ | _ | _ | _ | _ | _ |

**Headline findings** (rewrite these using your results):

- LightGBM reduced error by **X%** compared with the seasonal naive baseline.
- Raw quantile intervals covered **X%** of actual values against a 90% target. After calibration, coverage was **X%**.
- Demand follows a **U-shaped relationship with temperature**: it rises in both cold and hot conditions because of heating and cooling load.
- The largest errors occur during **_(for example, holidays and evening peak hours)_**.

## 3. Data

| Source | Content | Link |
|---|---|---|
| Kaggle: Hourly energy demand, generation, prices and weather (Spain) | Hourly demand, day-ahead price, and weather for 5 cities, 2015 to 2018 | _add link_ |

**Files used:** `energy_dataset.csv`, `weather_features.csv` (not included in this repo because of size and licensing; download them from Kaggle and place them in `data/raw/`).

**Preprocessing summary**

- Timestamps converted to UTC, then to `Europe/Madrid` local time for calendar features.
- Duplicate weather rows removed; temperature converted from Kelvin to Celsius.
- Mean temperature across the 5 cities used as a national weather signal.
- Short gaps (up to 3 hours) interpolated; remaining missing rows dropped.

## 4. Approach

1. **Exploratory analysis:** daily, weekly, and yearly seasonality; demand vs. temperature.
2. **Features:** hour, day of week, month, public-holiday flag, mean temperature, demand lags at 24 h and 168 h, and a rolling 7-day mean (shifted by 24 h).
3. **Baseline:** seasonal naive (same hour, previous week).
4. **Models:** Prophet with temperature regressor and Spanish holidays; LightGBM regressor.
5. **Uncertainty:** LightGBM quantile regression (5th and 95th percentiles), evaluated by coverage and interval width. Optional conformal calibration with MAPIE.
6. **Explainability:** SHAP summary plot for feature importance.
7. **Error analysis:** error by hour of day and by holiday vs. non-holiday.

**Validation:** strictly chronological split. Training on 2015 to 2017, testing on 2018. No random shuffling.

## 5. Assumptions and Limitations

Be explicit about these; reviewers value honesty over inflated results.

- **Actual weather used as a forecast proxy.** In production, a weather forecast would be used, which adds error. Results here are therefore somewhat optimistic.
- **National level only.** The Spain dataset has no regional demand, so hierarchical reconciliation is demonstrated only on a temporal hierarchy _(or remove this line if not done)_.
- **Single test year.** Results may not generalize to extreme events such as unusual heatwaves or the 2020 demand shock.
- **Price forecasting** is _(included / out of scope)_.

## 6. Repository Structure

```
.
├── README.md
├── requirements.txt
├── data/
│   ├── raw/              # Kaggle CSVs (not tracked)
│   └── processed/        # cleaned, feature-engineered data
├── notebooks/
│   └── grid_forecasting.ipynb
├── src/                  # optional: reusable functions
│   ├── features.py
│   └── evaluate.py
├── app/
│   └── streamlit_app.py  # optional dashboard
└── images/               # charts used in this README
```

## 7. How to Run

**Option A: Google Colab (recommended)**

1. Download the two CSV files from Kaggle and upload them to a Google Drive folder named `grid_project`.
2. Open `notebooks/grid_forecasting.ipynb` in Colab.
3. Run *Runtime → Run all*. The first cell installs dependencies and mounts Drive.

**Option B: Local**

```bash
git clone <your-repo-url>
cd <repo-folder>
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/grid_forecasting.ipynb
```

**Optional dashboard**

```bash
streamlit run app/streamlit_app.py
```

## 8. Tech Stack

Python 3.10+, pandas, NumPy, LightGBM, Prophet, statsmodels, SHAP, holidays, Matplotlib, and (optionally) MAPIE, neuralforecast, hierarchicalforecast, Streamlit.

Suggested `requirements.txt`:

```
pandas
numpy
matplotlib
lightgbm
prophet
statsmodels
shap
holidays
mapie
streamlit
```

## 9. Possible Extensions

- Replace actual weather with archived weather forecasts to remove the proxy assumption.
- Add N-BEATS (via `neuralforecast`) and compare against LightGBM.
- Build a true spatial hierarchy (region to national) using EIA-930 or Indian regional data, and reconcile with MinT.
- Add day-ahead price forecasting and evaluate the forecast in terms of money saved.
- Retrain on a rolling schedule and monitor for drift.

## 10. Author

**Your Name**  
[LinkedIn](#) | [GitHub](#) | [Email](mailto:you@example.com)

## 11. Acknowledgements

- Dataset: Kaggle contributors for the Spain energy and weather dataset (originally from ENTSO-E and Red Eléctrica de España).
- Libraries: LightGBM, Prophet, SHAP, and the open-source Python data community.

## License

MIT License. See `LICENSE` for details.
