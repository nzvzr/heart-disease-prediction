# Heart Disease Prediction using Machine Learning

This project builds and compares several machine learning models to predict the presence of heart disease based on clinical patient data.

The goal is to identify which models perform best and analyze the most important medical features associated with cardiovascular risk.

---

# Dataset

Dataset: Heart Disease dataset

- 918 observations
- 11 clinical features
- 1 target variable

Target variable:

```
HeartDisease
```

- 0 → No heart disease  
- 1 → Heart disease present

Typical features include:

- Age
- Sex
- ChestPainType
- RestingBP
- Cholesterol
- MaxHR
- ExerciseAngina
- Oldpeak
- ST_Slope

---

# Project Structure

```
heart-disease-prediction
│
├── notebooks
│   └── 01_heart_classification.ipynb
│
├── data
│   └── raw
│       └── heart.csv
│
├── results
│   ├── model_comparison.csv
│   ├── model_comparison.png
│   ├── roc_curves.png
│   ├── confusion_matrix.png
│   └── best_model.pkl
│
├── requirements.txt
└── README.md
```

---

# Installation

Create a virtual environment and install dependencies.

```
python -m venv .venv
```

Activate environment:

Windows

```
.venv\Scripts\activate
```

Install dependencies:

```
pip install -r requirements.txt
```

---

# How to Run the Project

Open the notebook:

```
notebooks/01_heart_classification.ipynb
```

Run all cells to:

1. Load and explore the dataset
2. Perform data preprocessing
3. Train multiple machine learning models
4. Evaluate model performance
5. Generate visualizations and results

---

# Machine Learning Models Tested

The following models were implemented and compared:

- k-Nearest Neighbors (kNN)
- Decision Tree
- Random Forest
- Logistic Regression
- Neural Network (MLP)
- Support Vector Machine (SVM)

---

# Evaluation Metrics

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

Cross-validation was also performed to estimate model robustness.

---

# Hyperparameter Optimization

The best performing model was further optimized using:

```
GridSearchCV
```

Parameters tuned for Random Forest include:

- number of trees
- maximum depth
- minimum samples per split

---

---

## Results

The best performing model was **Random Forest**, achieving strong performance on the test set.

### Model Comparison

![Model Comparison](results/model_comparison.png)

### ROC Curves

![ROC Curves](results/roc_curves.png)

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

---

## Key Findings

Important predictors of heart disease include:

- ST_Slope
- ChestPainType
- ExerciseAngina
- MaxHR
- Oldpeak

# Key Findings

Important predictors of heart disease include:

- ST_Slope
- ChestPainType
- ExerciseAngina
- MaxHR
- Oldpeak

Random Forest and Logistic Regression achieved the best predictive performance on this dataset.

---

# Possible Improvements

Future improvements could include:

- testing gradient boosting models (XGBoost / LightGBM)
- performing feature selection
- testing additional hyperparameter tuning
- validating the model on external datasets

---

# Author

Machine Learning project focused on medical classification and model comparison.
