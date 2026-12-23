# 20 - Store Sales - Time Series Forecasting

**Competition:** [store-sales-time-series-forecasting](https://www.kaggle.com/competitions/store-sales-time-series-forecasting)  
**Task:** Daily sales of Favorita stores  
**Metric:** RMSLE · **Teams:** 1,341

## Result

| | Score |
|---|---|
| My score | 0.51599 (public, ongoing competition) |
| 1st place | 0.32229 |
| 50th place | 0.35820 |

## What worked
Per store-family history averages (last 14 days, same weekday over 8 weeks) as features; RandomForest; time-based check

## What did not work
XGBoost same RMSE but 1,815 negative predictions; plain 14-day average RMSE 320 vs 298 with weekday adjustment

## Files
- `Store_Sales.ipynb` – notebook (English)
- `Store_Sales_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: `store_sales_model.pkl` (27 MB) is not in this repository because of its size; it is used in the Hugging Face app

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
