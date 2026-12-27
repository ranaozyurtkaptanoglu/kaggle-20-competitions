# 20 Kaggle Competitions

Twenty Kaggle competitions solved as the "Become a pro" assignment of an applied data science course. Every competition follows the same routine: exploratory analysis, a baseline, comparison of several models with a validation set, a look at what the top write-ups did, and a final submission to Kaggle. Only the methods taught in the course were used: no leaks, "magic" features or ensembles.

Each folder has an English and a Turkish notebook, a README with the results, a short Turkish story card (`Anlatim_Karti.md`) and the saved model.

| # | Competition | Topic | Metric | Teams | My score (private / public) | 1st place |
|---|---|---|---|---|---|---|
| 01 | [Ghouls, Goblins, and Ghosts... Boo!](01_Ghouls/) | Classification | Accuracy | 763 | 0.69565 | 0.80718 |
| 02 | [Spaceship Titanic](02_Spaceship_Titanic/) | Classification | Accuracy | 2,373 | 0.79541 | 0.86088 |
| 03 | [Multi-Class Prediction of Obesity Risk (PS S4E2)](03_Obesity_Risk/) | Classification | Accuracy | 3,589 | 0.90037 private / 0.90065 public | 0.91157 |
| 04 | [Classification with an Academic Success Dataset (PS S4E6)](04_Academic_Success/) | Classification | Accuracy | 2,691 | 0.83033 private / 0.82817 public | 0.84035 |
| 05 | [Binary Prediction of Poisonous Mushrooms (PS S4E8)](05_Poisonous_Mushrooms/) | Classification | MCC | 2,424 | 0.98233 private / 0.98254 public | 0.98514 |
| 06 | [Predict Health Outcomes of Horses (PS S3E22)](06_Horse_Health/) | Classification | Micro F1 | 1,543 | 0.70454 private / 0.80487 public | 0.78181 |
| 07 | [Ordinal Regression with a Wine Quality Dataset (PS S3E5)](07_Wine_Quality/) | Classification | Quadratic weighted kappa | 903 | 0.51888 private / 0.49830 public | 0.59674 |
| 08 | [Bike Sharing Demand](08_Bike_Sharing/) | Regression | RMSLE | 3,243 | 0.62510 | 0.33756 |
| 09 | [Mercedes-Benz Greener Manufacturing](09_Mercedes_Benz/) | Regression | R² | 3,824 | 0.53984 private / 0.54747 public | 0.55550 |
| 10 | [Regression with an Abalone Dataset (PS S4E4)](10_Abalone/) | Regression | RMSLE | 2,608 | 0.15409 private / 0.15462 public | 0.14374 |
| 11 | [Prediction of Wild Blueberry Yield (PS S3E14)](11_Blueberry/) | Regression | MAE | 1,877 | 348.56461 private / 357.26031 public | 327.388 |
| 12 | [Regression of Used Car Prices (PS S4E9)](12_Used_Car_Prices/) | Regression | RMSE | 3,068 | 63656.53 private / 72843.47 public | 62917 |
| 13 | [Predict Calorie Expenditure (PS S5E5)](13_Calorie_Expenditure/) | Regression | RMSLE | 4,318 | 0.06109 private / 0.05973 public | 0.05841 |
| 14 | [Regression with a Crab Age Dataset (PS S3E16)](14_Crab_Age/) | Regression | MAE | 1,431 | 1.42506 private / 1.42798 public | 1.33429 |
| 15 | [Tabular Playground Series - Jul 2022](15_TPS_Jul_2022/) | Clustering | Adjusted Rand Index | 1,254 | 0.26111 private / 0.25739 public | 0.83130 |
| 16 | [Sentiment Analysis on Movie Reviews](16_Movie_Reviews/) | NLP | Accuracy | 861 | 0.61749 | 0.76526 |
| 17 | [Kannada MNIST](17_Kannada_MNIST/) | Computer vision | Accuracy | 1,213 | 0.97300 private / 0.97220 public | 0.99600 |
| 18 | [Regression with a Flood Prediction Dataset (PS S4E5)](18_Flood_Prediction/) | Regression | R² | 2,794 | 0.86553 private / 0.86571 public | 0.86905 |
| 19 | [Regression with a Mohs Hardness Dataset (PS S3E25)](19_Mohs_Hardness/) | Regression | Median absolute error | 1,633 | 0.65065 private / 0.62353 public | — |
| 20 | [Store Sales - Time Series Forecasting](20_Store_Sales/) | Time series | RMSLE | 1,341 | 1.53307 (public, ongoing competition) | 0.32229 |

All submissions were made after the competitions closed (late submissions), except Store Sales, which is still open.

## Notes

- Competition data is not included; each notebook expects the files from its competition page.
- The Poisonous Mushrooms model (`mushroom_model.pkl`, 63 MB) is too large for a web upload, so it is not in this repository; it is used in the Hugging Face app.
- In December 2026 all notebooks were revised to use only the methods shown in the course, so some scores are lower than in the first version (for example Store Sales, which no longer uses past-sales averages).
- 17 Kannada MNIST is a code competition: its notebook was run on Kaggle with internet disabled.
- A Streamlit app with the saved models: [Hugging Face Space](https://huggingface.co/spaces/ranaozyurtkaptanoglu/kaggle-20-competitions).

Author: Rana Özyurt Kaptanoğlu
