# 06 - Predict Health Outcomes of Horses (PS S3E22)

**Competition:** [playground-series-s3e22](https://www.kaggle.com/competitions/playground-series-s3e22)  
**Task:** Multiclass: lived / died / euthanized  
**Metric:** Micro F1 · **Teams:** 1,543

## Result

| | Score |
|---|---|
| My score | 0.73636 private / 0.79268 public (late) |
| 1st place | 0.78181 |
| 50th place | 0.76363 |

## What worked
XGBoost; missing values as their own category (0.7417); scaling rescued LogisticRegression (0.56 -> 0.70)

## What did not work
Mode filling (0.7401), dropping hospital_number (0.7409); CatBoost 0.7352, GradientBoosting 0.7312

## Files
- `Horse_Health.ipynb` – notebook (English)
- `Horse_Health_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
