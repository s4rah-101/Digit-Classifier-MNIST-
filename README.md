# Digit Classifier (MNIST, 8×8)

A Jupyter notebook that predicts which digit (0–9) is shown in an 8×8 grayscale image.
Three classifiers are **implemented from scratch with NumPy** and then compared with their scikit-learn equivalents.

## Overview

- **Data:** MNIST (70,000 images, 28×28), downsampled to 8×8 by cropping the blank border and averaging 3×3 blocks, giving 64 features per image.
- **Split:** one stratified 80/20 train/test split (55,999 / 14,001 images), shared by all models.
- **Models (from scratch):**
  - Decision tree (CART, Gini impurity)
  - Linear SVM
  - RBF SVM

  Both SVMs use an SMO solver, combined into one-vs-one classifiers.
- **Evaluation:** accuracy, macro F1, a confusion matrix for each model and examples of misclassified digits.
- **Demo:** an interactive slider to pick a test image and see each model's prediction.
- **Comparison:** the same three models trained with scikit-learn on the same data.

## Results

| Model | Accuracy (ours) | Accuracy (scikit-learn) | Macro F1 (ours) |
|---|---|---|---|
| **RBF SVM** | **0.959** | 0.958 | **0.958** |
| Linear SVM | 0.919 | 0.919 | 0.918 |
| Decision tree | 0.880 | 0.881 | 0.879 |

The RBF SVM performs best. Its most common mistakes are 4 ↔ 9, 3 ↔ 5 and 7 ↔ 9, digits that look alike at 8×8 resolution.
Each from-scratch model's accuracy is within 0.001 of scikit-learn's.

## How to run

1. Download the MNIST IDX files as `archive.zip` (for example the [Kaggle MNIST dataset](https://www.kaggle.com/datasets/hojjatk/mnist-dataset)) and place it next to the notebook.
2. Install the requirements:
   ```bash
   pip install numpy matplotlib ipywidgets scikit-learn
   ```
3. Open the notebook in Jupyter or Google Colab and run all cells. In Colab, you'll be asked to upload `archive.zip`.

scikit-learn is needed only for the comparison section. Training all models takes a few minutes.

## Tech stack

Python · NumPy · Matplotlib · ipywidgets · scikit-learn (comparison only)
