# 09 - Mercedes-Benz Greener Manufacturing

**Competition:** [mercedes-benz-greener-manufacturing](https://www.kaggle.com/competitions/mercedes-benz-greener-manufacturing)  
**Task:** Car testing time  
**Metric:** R² · **Teams:** 3,824

## Result

| | Score |
|---|---|
| My score | 0.54563 private / 0.54798 public (late) |
| 1st place | 0.55550 |
| 50th place | 0.55315 |

## What worked
GradientBoosting with LabelEncoder (0.5423 vs get_dummies 0.521); removing y>150 outliers from training only (0.5494); dropping 12 constant columns

## What did not work
get_dummies; DecisionTree (0.17) and XGBoost (0.47) overfit the many 0/1 columns

## Files
- `Mercedes_Benz.ipynb` – notebook (English)
- `Mercedes_Benz_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
