# Forecasting GB National Electricity Demand

Short-term forecasting of half-hourly national electricity demand for Great Britain, using live 2026 data from the **National Energy System Operator (NESO)** public API.

Built during the AI & ML Internship Programme at London Success Academy (2026).

**Tech:** Python · pandas · Prophet · matplotlib · REST API

## Results (14-day hold-out)

| Model | MAE (MW) | MAPE |
|---|---|---|
| Seasonal naive (same half-hour, one week earlier) | 1,765 | 7.94% |
| Prophet: daily + weekly + yearly seasonality | 26,093 | 118.07% |
| **Prophet: daily + weekly seasonality** | **1,713** | **7.68%** |

## Key findings

- **Midday is the hardest time to forecast.** Baseline error rises from ~500 MW overnight to ~3,700 MW in the early afternoon.
- **Rooftop solar drives that error.** Baseline error correlates with embedded solar generation (r = 0.51); in the final Prophet model the correlation falls to r = 0.20.
- **A model failure diagnosed:** Prophet with yearly seasonality produced a 118% error because it had less than one year of history to learn a yearly cycle from. Removing yearly seasonality fixed it, and the model then beat the baseline.
- **Clock changes are not missing data.** The two "missing" half-hours on 29 March 2026 come from the switch to British Summer Time, a 23-hour day with 46 settlement periods.

## Run it

```bash
pip install pandas requests matplotlib prophet
jupyter notebook forecasting.ipynb
```

The notebook pulls the data directly from the NESO API, so no data files are needed.

## Next steps

- Page through the API to retrieve every record (the current request limit returns 12,000 of 12,286 rows).
- Add lag, calendar and solar features and compare a gradient-boosting model against Prophet.
- Evaluate with rolling-origin backtesting across several periods instead of a single 14-day window.

## Related

[UK Electricity Demand SQL](https://github.com/Tosin1611/UK-Electricity-Demand-SQL): a SQL pipeline, star schema and Power BI dashboard built on the same NESO data.
