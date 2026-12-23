# 17 - Kannada MNIST

**Competition:** [Kannada-MNIST](https://www.kaggle.com/competitions/Kannada-MNIST)  
**Task:** Handwritten Kannada digits 0-9  
**Metric:** Accuracy · **Teams:** 1,213

## Result

| | Score |
|---|---|
| My score | 0.97320 private / 0.96980 public (late) |
| 1st place | 0.99600 |
| 50th place | 0.99080 |

## What worked
Instructor's day12 Keras CNN (Conv2D 32/64 + MaxPooling + Dense 128), 20 epochs on CPU; validation 0.9897

## What did not work
Generalises less to other handwriting: Dig-MNIST 0.7463; T4 GPU failed with XLA error; first version rejected (internet on)

## Files
- `Kannada_MNIST.ipynb` – notebook (English)
- `Kannada_MNIST_TR.ipynb` – notebook (Turkish)
- `Anlatim_Karti.md` – short step-by-step story of the project (Turkish)
- saved model: see the `.pkl` / `.h5` file in this folder

The competition data is not included (Kaggle rules); download it from the competition page and put the files next to the notebook.
