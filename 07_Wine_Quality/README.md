# 07 - Ordinal Regression with a Wine Quality Dataset (PS S3E5)

**Competition:** [playground-series-s3e5](https://www.kaggle.com/competitions/playground-series-s3e5)  
**Task:** Ordinal: wine quality score  
**Metric:** Quadratic weighted kappa · **Teams:** 903

## Result

| | Score |
|---|---|
| My score | 0.51832 private / 0.49400 public (late) |
| 1st place | 0.59674 |
| 50th place | 0.58220 |

## What worked
GradientBoosting regression + rounding (QWK 0.5144); choosing by QWK instead of accuracy [approved additions: cohen_kappa_score quadratic, .round()]

## What did not work
Classification (QWK 0.48); LogisticRegression best accuracy but QWK 0.42; alcohol*sulphates feature (0.5089); Lasso/ElasticNet predict a constant

## Files
- `Wine_Quality.ipynb` – notebook (English)
- `Wine_Quality_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
