# 05 - Binary Prediction of Poisonous Mushrooms (PS S4E8)

**Competition:** [playground-series-s4e8](https://www.kaggle.com/competitions/playground-series-s4e8)  
**Task:** Binary: edible or poisonous  
**Metric:** MCC · **Teams:** 2,424

## Result

| | Score |
|---|---|
| My score | 0.98233 private / 0.98254 public (late) |
| 1st place | 0.98514 |
| 50th place | 0.98503 |

## What worked
XGBoost on all 3.1M rows; missing values kept as their own category with LabelEncoder (0.9906 sample acc; full data 0.9912)

## What did not work
Mode filling (0.9893), dropping mostly-empty columns (0.9902), get_dummies with 281 columns (no gain, much slower); LogisticRegression 0.64

## Files
- `Poisonous_Mushrooms.ipynb` – notebook (English)
- `Poisonous_Mushrooms_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
