# 13 - Predict Calorie Expenditure (PS S5E5)

**Competition:** [playground-series-s5e5](https://www.kaggle.com/competitions/playground-series-s5e5)  
**Task:** Calories burned in a workout  
**Metric:** RMSLE · **Teams:** 4,318

## Result

| | Score |
|---|---|
| My score | 0.06109 private / 0.05973 public (late) |
| 1st place | 0.05841 |
| 50th place | 0.05855 |

## Approach
Only methods taught in the course were used.

**Final model:** CatBoost regression on all columns (validation R² 0.997, RMSE 3.56); negative predictions set to 0.

## Files
- `Calorie_Expenditure.ipynb` – notebook (English)
- `Calorie_Expenditure_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
