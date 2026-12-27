# 06 - Predict Health Outcomes of Horses (PS S3E22)

**Competition:** [playground-series-s3e22](https://www.kaggle.com/competitions/playground-series-s3e22)  
**Task:** Multiclass: lived / died / euthanized  
**Metric:** Micro F1 · **Teams:** 1,543

## Result

| | Score |
|---|---|
| My score | 0.70454 private / 0.80487 public (late) |
| 1st place | 0.78181 |
| 50th place | 0.76363 |

## Approach
Only methods taught in the course were used.

**Final model:** Gradient Boosting; hospital_number dropped, missing text values as their own category, get_dummies(drop_first=True).

## Files
- `Horse_Health.ipynb` – notebook (English)
- `Horse_Health_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
