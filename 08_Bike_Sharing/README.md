# 08 - Bike Sharing Demand

**Competition:** [bike-sharing-demand](https://www.kaggle.com/competitions/bike-sharing-demand)  
**Task:** Hourly bike rental count  
**Metric:** RMSLE · **Teams:** 3,243

## Result

| | Score |
|---|---|
| My score | 0.47043 (late) |
| 1st place | 0.33756 |
| 50th place | 0.36945 |

## What worked
Hour/month/year/weekday from datetime (RMSE 153 -> 42.5); RandomForest with zero negative predictions; time-based check (train days 1-14, test 15-19)

## What did not work
XGBoost/CatBoost lower RMSE but 167/181 negative predictions (bad for RMSLE); linear models ~142; casual/registered dropped (leakage)

## Files
- `Bike_Sharing.ipynb` – notebook (English)
- `Bike_Sharing_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
