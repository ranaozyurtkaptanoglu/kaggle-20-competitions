# 10 - Regression with an Abalone Dataset (PS S4E4)

**Competition:** [playground-series-s4e4](https://www.kaggle.com/competitions/playground-series-s4e4)  
**Task:** Abalone age (rings)  
**Metric:** RMSLE · **Teams:** 2,608

## Result

| | Score |
|---|---|
| My score | 0.14783 private / 0.14796 public (late) |
| 1st place | 0.14374 |
| 50th place | 0.14431 |

## What worked
CatBoost on raw features with Sex one-hot (RMSE 1.8261); tree models never predict below 1 ring

## What did not work
Shell-weight ratio feature (XGB 1.8502 -> 1.8546); scaling had no effect on LinearRegression (1.9861); Lasso 3.18

## Files
- `Abalone.ipynb` – notebook (English)
- `Abalone_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
