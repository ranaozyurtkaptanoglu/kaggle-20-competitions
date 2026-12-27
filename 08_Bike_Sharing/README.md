# 08 - Bike Sharing Demand

**Competition:** [bike-sharing-demand](https://www.kaggle.com/competitions/bike-sharing-demand)  
**Task:** Hourly bike rental count  
**Metric:** RMSLE · **Teams:** 3,243

## Result

| | Score |
|---|---|
| My score | 0.62510 (late) |
| 1st place | 0.33756 |
| 50th place | 0.36945 |

## Approach
Only methods taught in the course were used.

**Final model:** CatBoost regression with hour, month, year and day-name columns; negative predictions set to 0.

## Files
- `Bike_Sharing.ipynb` – notebook (English)
- `Bike_Sharing_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
