# 03 - Multi-Class Prediction of Obesity Risk (PS S4E2)

**Competition:** [playground-series-s4e2](https://www.kaggle.com/competitions/playground-series-s4e2)  
**Task:** Multiclass: obesity level  
**Metric:** Accuracy · **Teams:** 3,589

## Result

| | Score |
|---|---|
| My score | 0.90037 private / 0.90065 public (late) |
| 1st place | 0.91157 |
| 50th place | 0.91058 |

## Approach
Only methods taught in the course were used.

**Final model:** Gradient Boosting on all columns, text columns turned into numbers with get_dummies(drop_first=True).

## Files
- `Obesity_Risk.ipynb` – notebook (English)
- `Obesity_Risk_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
