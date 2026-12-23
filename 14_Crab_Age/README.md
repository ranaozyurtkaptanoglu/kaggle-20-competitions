# 14 - Regression with a Crab Age Dataset (PS S3E16)

**Competition:** [playground-series-s3e16](https://www.kaggle.com/competitions/playground-series-s3e16)  
**Task:** Crab age  
**Metric:** MAE · **Teams:** 1,431

## Result

| | Score |
|---|---|
| My score | 1.40654 private / 1.40822 public (late) |
| 1st place | 1.33429 |
| 50th place | 1.33715 |

## What worked
CatBoost with Sex one-hot (MAE 1.3946), same winner as Abalone

## What did not work
Dropping Sex (1.4203); LinearRegression 1.478

## Files
- `Crab_Age.ipynb` – notebook (English)
- `Crab_Age_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
