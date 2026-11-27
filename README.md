# COMP3009 Machine Learning – Lab Solutions

Worked solutions for the COMP3009 lab sessions. Every notebook is executed, so outputs and plots are visible on GitHub.

| Lab | Notebook | Topic |
|---|---|---|
| 1 | [Lab1.ipynb](Lab1.ipynb) | Linear regression: least squares, gradient descent, SGD |
| 2 | [Lab2.ipynb](Lab2.ipynb) | WDBC feature analysis, pre-processing, PCA, feature selection |
| 3 | [Lab3.ipynb](Lab3.ipynb) | Logistic regression, Naive Bayes, KNN (incl. from scratch), SVM |
| 4 | [Lab4.ipynb](Lab4.ipynb) | Decision trees, random forests, MLP, overfitting |
| 5 | [Lab5.ipynb](Lab5.ipynb) | K-fold CV, confusion matrix, ROC, nested CV |
| 6 | [Lab6.ipynb](Lab6.ipynb) | TensorFlow/Keras MLP, CV, TensorBoard, checkpoints, early stopping |
| 7 | [Lab7.ipynb](Lab7.ipynb) | CNNs: augmentation/dropout, segmentation with soft Dice loss, transfer learning, VAE, DCGAN |

Lab briefs are on the module Moodle page (not redistributed here). `WDBC.csv` is the [UCI Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) dataset (CC BY 4.0).

## Setup

```powershell
python -m venv .venv
.venv\Scripts\pip install numpy pandas scikit-learn matplotlib seaborn scipy jupyter tensorflow tensorboard
.venv\Scripts\jupyter notebook
```

Labs 6–7 also run on Google Colab (for Lab 6 upload `WDBC.csv` and set `DATA = '/content/sample_data/WDBC.csv'`).
Lab 7 uses small subsets and few epochs so it finishes on a CPU; increase them on a GPU.
