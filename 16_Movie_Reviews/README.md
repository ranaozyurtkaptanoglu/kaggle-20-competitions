# 16 - Sentiment Analysis on Movie Reviews

**Competition:** [sentiment-analysis-on-movie-reviews](https://www.kaggle.com/competitions/sentiment-analysis-on-movie-reviews)  
**Task:** 5-level sentiment of phrases  
**Metric:** Accuracy · **Teams:** 861

## Result

| | Score |
|---|---|
| My score | 0.62288 (late) |
| 1st place | 0.76526 |
| 50th place | 0.65932 |

## What worked
CountVectorizer with word pairs (1,2) + LogisticRegression (0.6622 random split); sentence-based check (0.5913) for honest estimate

## What did not work
TF-IDF (0.6374); BernoulliNB 0.6018, DecisionTree 0.6007, RandomForest 0.6334 (slow)

## Files
- `Movie_Reviews.ipynb` – notebook (English)
- `Movie_Reviews_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
