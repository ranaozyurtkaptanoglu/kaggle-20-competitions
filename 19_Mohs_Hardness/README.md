# 19 - Regression with a Mohs Hardness Dataset (PS S3E25)

**Competition:** [playground-series-s3e25](https://www.kaggle.com/competitions/playground-series-s3e25)  
**Task:** Mineral hardness from atomic properties  
**Metric:** Median absolute error · **Teams:** 1,633

## Result

| | Score |
|---|---|
| My score | 0.64108 private / 0.64068 public (late) |
| 1st place | — |
| 50th place | — |

## What worked
CatBoost on raw features (MAE 0.903; also best by MedAE); scaling helped KNN (1.062 -> 0.998)

## What did not work
LinearRegression 1.18; DecisionTree 1.21

## Files
- `Mohs_Hardness.ipynb` – notebook (English)
- `Mohs_Hardness_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
