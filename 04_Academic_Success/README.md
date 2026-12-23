# 04 - Classification with an Academic Success Dataset (PS S4E6)

**Competition:** [playground-series-s4e6](https://www.kaggle.com/competitions/playground-series-s4e6)  
**Task:** Multiclass: graduate / dropout / enrolled  
**Metric:** Accuracy · **Teams:** 2,691

## Result

| | Score |
|---|---|
| My score | 0.83506 private / 0.83395 public (late) |
| 1st place | 0.84035 |
| 50th place | 0.83805 |

## What worked
CatBoost on raw features (0.8322 CV); MinMax scaling for LR (0.7365 -> 0.8175)

## What did not work
approved/enrolled ratio features (XGB 0.8321 -> 0.8305)

## Files
- `Academic_Success.ipynb` – notebook (English)
- `Academic_Success_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
