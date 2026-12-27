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

## Approach
Only methods taught in the course were used.

**Final model:** Random Forest on a 200,000-row sample; missing text values kept as their own category, LabelEncoder.

## Files
- `Poisonous_Mushrooms.ipynb` – notebook (English)
- `Poisonous_Mushrooms_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: `mushroom_model.pkl` is too large for GitHub; it is used in the Hugging Face app

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
