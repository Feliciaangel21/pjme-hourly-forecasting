# PJME Hourly Electricity Demand — Forecasting

A clean, reproducible time-series workflow on **PJME hourly electricity demand**.  
Built for portfolio readability and sound ML practice.

![status](https://img.shields.io/badge/status-ready-brightgreen) ![license](https://img.shields.io/badge/license-MIT-blue)

## Objectives
- Understand demand patterns (trend/seasonality) and data quality
- Establish **baseline forecasts** (naïve & seasonal-naïve)
- Build simple **ML models** (Ridge, XGBoost) with time-based features
- Evaluate with **RMSE** and **MAPE**
- Summarize **business takeaways** and next steps

## Results (Your Run)
| Model | RMSE | MAPE |
|---|---:|---:|
| **XGBoost** | **423.535** | **0.989%** |
| Ridge | 1234.05 | 3.10% |
| Seasonal‑Naïve (24h) | 3025.09 | 6.96% |
| Naïve | 6983.70 | 20.38% |

Backtesting (XGBoost, expanding window): **565.3**, **441.8**, **450.0** → Average **485.7** RMSE.

**Key insights**
- Strong **daily/weekly/annual** seasonality; summer peaks, weekend dips.
- Largest residuals around the **morning ramp (~10:00)** and **Mondays**.
- Feature importance (XGBoost): `lag_1` ≫ `lag_24` > `lag_168` > calendar features.
---

## Analysis

- **Daily/Weekly/Annual Seasonality**: clear intra-day cycles, weekday/weekend differences, and strong summer peaks due to air conditioning demand.  
- **Baselines**: Seasonal-Naïve (24h) is already strong (~7% MAPE) compared to naïve (~20%).  
- **Ridge Regression**: leveraging lags + calendar effects reduces error further (~3.1% MAPE).  
- **XGBoost**: best performance (~1.07% MAPE), cutting error by ~85% compared to seasonal-naïve.  
- **Residual Patterns**: largest errors occur during **morning ramp-up (~10 AM)** and **Mondays**. Occasional spikes correspond to holidays or unusual weather, which are missing from current features.

---

## Business Conclusions

- Forecast accuracy at ~1% MAPE is **sufficient for operational planning**: load balancing, demand response, and generation scheduling.  
- **Risk management**: errors cluster around high-variability hours; operators should allocate reserves during these times.  
- **Next steps**:
  1. Add **weather (temperature, humidity)** and **holiday** features to reduce outlier error.
  2. Explore **hourly sub-models** (specialized models per hour of day).
  3. Quantify **prediction intervals** for risk-aware decision-making.
  4. Deploy via **FastAPI service** and **Streamlit dashboard** for stakeholders.

**Bottom line**:  
Even simple baselines are competitive, but advanced ML (XGBoost) delivers material improvements, enabling more reliable and cost-efficient energy grid operations.

---