# 11 - Prediction of Wild Blueberry Yield (PS S3E14)

**Competition:** [playground-series-s3e14](https://www.kaggle.com/competitions/playground-series-s3e14)  
**Task:** Blueberry yield  
**Metric:** MAE · **Teams:** 1,877

## Result

| | Score |
|---|---|
| My score | 347.27719 private / 355.47491 public (late) |
| 1st place | 327.388 |
| 50th place | 328.818 |

## What worked
GradientBoosting on raw features (MAE 354.55); fruitset explains most of yield

## What did not work
Dropping 5 near-identical temperature columns (355.23); LinearRegression 370.61

## Files
- `Blueberry.ipynb` – notebook (English)
- `Blueberry_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
