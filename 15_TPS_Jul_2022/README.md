# 15 - Tabular Playground Series - Jul 2022

**Competition:** [tabular-playground-series-jul-2022](https://www.kaggle.com/competitions/tabular-playground-series-jul-2022)  
**Task:** Unsupervised: group the rows  
**Metric:** Adjusted Rand Index · **Teams:** 1,254

## Result

| | Score |
|---|---|
| My score | 0.26111 private / 0.25739 public (late) |
| 1st place | 0.83130 |
| 50th place | 0.81986 |

## Approach
Only methods taught in the course were used.

**Final model:** KMeans with 6 clusters on the 14 informative columns (StandardScaler).

## Files
- `TPS_Jul_2022.ipynb` – notebook (English)
- `TPS_Jul_2022_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
