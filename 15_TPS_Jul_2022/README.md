# 15 - Tabular Playground Series - Jul 2022

**Competition:** [tabular-playground-series-jul-2022](https://www.kaggle.com/competitions/tabular-playground-series-jul-2022)  
**Task:** Unsupervised: group the rows  
**Metric:** Adjusted Rand Index · **Teams:** 1,254

## Result

| | Score |
|---|---|
| My score | 0.26117 private / 0.25747 public (late; 5 submissions compared) |
| 1st place | 0.83130 |
| 50th place | 0.81986 |

## What worked
Correlation table separates 14 informative columns from 15 noise columns; StandardScaler + KMeans; k chosen with Kaggle feedback (k=6 best)

## What did not work
Silhouette/elbow give no clear k; noise removal barely changed ARI (0.24185 -> 0.24205); KMeans assumes round equal-size clusters

## Files
- `TPS_Jul_2022.ipynb` – notebook (English)
- `TPS_Jul_2022_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
