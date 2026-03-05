# Heart Disease Prediction (heart.csv)

This repository contains a reproducible machine learning pipeline for predicting heart disease using the `heart.csv` dataset.

---

# Project Overview

Goal: build and evaluate classification models to predict the presence of heart disease from patient features (clinical measurements).

Typical workflow:

1. Data loading and exploration  
2. Data preprocessing  
3. Model training  
4. Model evaluation  
5. Result visualization  

---

# Repository Structure

```
heart-disease-prediction/
├── notebooks/        Exploration + training notebooks
├── src/              Reusable Python modules (training/evaluation)
├── data/             Dataset folder (heart.csv)
├── results/          Generated figures, tables, and metrics
├── requirements.txt  Python dependencies
└── README.md
```

---

# Dataset

Place `heart.csv` in:

```
data/raw/heart.csv
```

# Installation

Create a virtual environment and install dependencies.

### Windows

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### Mac / Linux

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

# How to Run

1. Open the notebook:

```
notebooks/01_heart_classification.ipynb
```

2. Run all cells.

The notebook will:

- Load the dataset
- Train classification models
- Evaluate performance
- Generate visualizations

---

# Models & Evaluation

Typical models used:

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)

Evaluation metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

Visualizations:

- Confusion matrix
- ROC curve
- Feature importance (if applicable)

---

# Results

Outputs such as figures and evaluation metrics are saved in:

```
results/
```

Examples:

- confusion matrix
- ROC curve
- model performance tables

---

# Future Improvements

Possible extensions:

- Hyperparameter tuning
- Cross-validation pipelines
- Feature selection
- Gradient boosting models (XGBoost / LightGBM)
- Model deployment (API)

---

# License

This project is intended for academic and educational purposes.