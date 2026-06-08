# Titanic Survival Classification

This project uses the Titanic dataset in `train.csv` to build and evaluate a supervised classification model.

## Files

- `titanic_classification.ipynb`: the complete executed notebook with all computation and visible results.
- `train.csv`: the dataset used by the notebook.
- `README.md`: this overview.

## Notebook Contents

- Dataset preview and basic inspection
- Target distribution and missing-value summary
- Titanic feature engineering
- Train/test split
- K-Nearest Neighbors training and `k` tuning
- Fine-tuned KNN with added features and broader hyperparameter tuning
- Base KNN vs fine-tuned KNN accuracy and F1 comparison
- Comparison with Logistic Regression and Decision Tree baselines
- Classification report
- Confusion matrix table and plotted confusion matrix
- Demo predictions for new passenger examples

## Run

Open `titanic_classification.ipynb` in Jupyter or VS Code and run the cells from top to bottom. The outputs are already embedded in the notebook, so separate output files are not required.

The notebook uses `pandas`, `scikit-learn`, and `matplotlib`.
