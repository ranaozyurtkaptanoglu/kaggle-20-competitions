# 20 - Store Sales - Time Series Forecasting

**Competition:** [store-sales-time-series-forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting)  
**Task:** Daily sales of Favorita stores  
**Metric:** RMSLE · **Teams:** 1,341

## Result

| | Score |
|---|---|
| My score | 1.53307 (public, competition still open) |
| 1st place | 0.32229 |
| 50th place | 0.35820 |

## Approach
Only methods taught in the course were used.

**Final model:** CatBoost regression on the 2017 data with date, store, product family and promotion columns (validation R² 0.950); negative predictions set to 0. Past-sales averages were not used.

## Files
- `Store_Sales.ipynb` – notebook (English)
- `Store_Sales_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: `store_sales_model.pkl` (CatBoost, 1.1 MB)

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
