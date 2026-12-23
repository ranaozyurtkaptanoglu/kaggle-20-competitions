# 12 - Regression of Used Car Prices (PS S4E9)

**Competition:** [playground-series-s4e9](https://www.kaggle.com/competitions/playground-series-s4e9)  
**Task:** Used car price  
**Metric:** RMSE · **Teams:** 3,068

## Result

| | Score |
|---|---|
| My score | 63596.68 private / 72785.60 public (late) |
| 1st place | 62917 |
| 50th place | 63041 |

## What worked
GradientBoosting with LabelEncoder on all text columns, missing as "yok" (RMSE 72,957)

## What did not work
Dropping colour columns (73,007); removing >$1M cars from training (tiny gain, not used); DecisionTree 113,744

## Files
- `Used_Car_Prices.ipynb` – notebook (English)
- `Used_Car_Prices_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
