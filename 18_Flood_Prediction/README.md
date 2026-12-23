# 18 - Regression with a Flood Prediction Dataset (PS S4E5)

**Competition:** [playground-series-s4e5](https://www.kaggle.com/competitions/playground-series-s4e5)  
**Task:** Flood probability from 20 risk factors  
**Metric:** R² · **Teams:** 2,794

## Result

| | Score |
|---|---|
| My score | 0.86709 private / 0.86735 public (late) |
| 1st place | 0.86905 |
| 50th place | 0.86899 |

## What worked
Sum of the 20 risk scores as a feature (XGB 0.8107 -> 0.8668); CatBoost on full data

## What did not work
XGBoost without the sum (0.8107); LinearRegression 0.8445

## Files
- `Flood_Prediction.ipynb` – notebook (English)
- `Flood_Prediction_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
