# 01 - Ghouls, Goblins, and Ghosts... Boo!

**Competition:** [ghouls-goblins-and-ghosts-boo](https://www.kaggle.com/competitions/ghouls-goblins-and-ghosts-boo)  
**Task:** Multiclass: which monster is it?  
**Metric:** Accuracy · **Teams:** 763

## Result

| | Score |
|---|---|
| My score | 0.73534 |
| 1st place | 0.80718 (#1 overfit 1.0) |
| 50th place | 0.75236 |

## What worked
Dropping color (+), MinMaxScaler (+), Logistic Regression best in 5-split average (0.781)

## What did not work
Color (-0.027), product features (-0.011), tree models overfit, BernoulliNB fails on continuous data

## Files
- `Ghouls.ipynb` – notebook (English)
- `Ghouls_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
