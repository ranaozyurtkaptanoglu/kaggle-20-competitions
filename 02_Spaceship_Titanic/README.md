# 02 - Spaceship Titanic

**Competition:** [spaceship-titanic](https://www.kaggle.com/competitions/spaceship-titanic)  
**Task:** Binary: was the passenger transported?  
**Metric:** Accuracy · **Teams:** 2,373

## Result

| | Score |
|---|---|
| My score | 0.80009 (rank ~1634/2374) |
| 1st place | 0.86088 (#1-2 suspicious) |
| 50th place | 0.82721 |

## What worked
Cabin deck/side (+0.011), spending NaN = 0, CatBoost best (0.8035 in 5-split average)

## What did not work
Total spending feature (no change), scaling (worse for tree models), DecisionTree overfits

## Files
- `Spaceship_Titanic.ipynb` – notebook (English)
- `Spaceship_Titanic_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
