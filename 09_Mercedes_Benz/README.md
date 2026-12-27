# 09 - Mercedes-Benz Greener Manufacturing

**Competition:** [mercedes-benz-greener-manufacturing](https://www.kaggle.com/competitions/mercedes-benz-greener-manufacturing)  
**Task:** Car testing time  
**Metric:** R² · **Teams:** 3,824

## Result

| | Score |
|---|---|
| My score | 0.53984 private / 0.54747 public (late) |
| 1st place | 0.55550 |
| 50th place | 0.55315 |

## Approach
Only methods taught in the course were used.

**Final model:** Gradient Boosting regression; the top 2% of testing times removed as outliers, constant columns dropped, LabelEncoder on X0-X8.

## Files
- `Mercedes_Benz.ipynb` – notebook (English)
- `Mercedes_Benz_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
