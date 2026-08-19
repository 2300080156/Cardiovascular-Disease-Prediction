# Cardiovascular Disease Prediction

Machine learning project to predict the presence of cardiovascular disease from
patient clinical and lifestyle data, using the Kaggle Cardiovascular Disease
dataset (70,000 records).

Heart disease accounts for roughly 28% of all deaths worldwide. This project
builds and compares five classification models to support early, data-driven
detection of cardiovascular disease.

## Repository Structure

```
cardiovascular-disease-prediction/
├── data/
│   └── cardio_train.csv              # Raw dataset (70,000 records, 13 columns)
├── notebooks/
│   └── cardio_disease_prediction.ipynb   # Full analysis: preprocessing, EDA, modeling
├── reports/
│   └── Cardiovascular_Disease_Prediction_Report.docx  # Written report with findings
├── docs/
│   └── Project_Brief.docx            # Original project requirements
├── requirements.txt                  # Python dependencies
├── .gitignore
└── README.md
```

## Project Workflow / Work Plan

| Stage | Task | Status |
|---|---|---|
| 1 | Data collection & inspection | ✅ Done |
| 2 | Data preprocessing (cleaning, outlier removal, feature engineering) | ✅ Done |
| 3 | Exploratory Data Analysis & visualizations | ✅ Done |
| 4 | Correlation analysis | ✅ Done |
| 5 | Model building — Logistic Regression, KNN, SVM, Decision Tree, Random Forest | ✅ Done |
| 6 | Model evaluation & accuracy comparison | ✅ Done |
| 7 | Final model selection | ✅ Done |
| 8 | Report writeup | ✅ Done |
| 9 | Hyperparameter tuning (stretch goal) | ⬜ Not started |
| 10 | Cross-validation for robustness (stretch goal) | ⬜ Not started |
| 11 | Try gradient boosting (XGBoost/LightGBM) (stretch goal) | ⬜ Not started |
| 12 | Deployment (e.g. simple web app / API) (stretch goal) | ⬜ Not started |

## Dataset

- **Source:** Cardiovascular Disease dataset (Kaggle-style, `cardio_train.csv`)
- **Records:** 70,000 patients
- **Target:** `cardio` (0 = no disease, 1 = disease present), nearly balanced (~50/50)
- **Features:** age, gender, height, weight, systolic/diastolic blood pressure,
  cholesterol, glucose, smoking, alcohol intake, physical activity

## Methodology

1. **Preprocessing** — dropped non-predictive `id` column, converted age to years,
   engineered BMI, removed physiologically impossible blood pressure and extreme
   height/weight outliers (~22% of rows removed).
2. **EDA** — target balance, age distribution, categorical/lifestyle factors vs.
   disease status, boxplots of BP/BMI by disease status.
3. **Correlation analysis** — full feature correlation heatmap; systolic BP, age,
   and cholesterol are the strongest linear predictors of disease.
4. **Modeling** — trained 5 classifiers on an 80/20 train-test split with feature
   scaling for distance/margin-based models.

## Results

| Rank | Model | Accuracy |
|---|---|---|
| 1 | Support Vector Machine (SVM) | 73.73% |
| 2 | Random Forest | 73.66% |
| 3 | Logistic Regression | 73.25% |
| 4 | Decision Tree | 73.11% |
| 5 | K-Nearest Neighbors (KNN) | 72.52% |

**Best model:** SVM (RBF kernel), with balanced precision/recall across both classes.
Full breakdown, plots, and discussion are in the notebook and report.

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/cardiovascular-disease-prediction.git
cd cardiovascular-disease-prediction
```

### 2. Set up environment
```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook notebooks/cardio_disease_prediction.ipynb
```

## Report

The full written report (introduction, methodology, EDA findings, model
comparison, conclusion, and future work) is available at:
[`reports/Cardiovascular_Disease_Prediction_Report.docx`](reports/Cardiovascular_Disease_Prediction_Report.docx)

## Future Work

- Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
- K-fold cross-validation for more robust accuracy estimates
- Gradient boosting methods (XGBoost, LightGBM)
- Additional clinical features (family history, lipid panels) if available
- Simple deployment (Flask/Streamlit app or REST API) for interactive predictions

## License

This project is for educational purposes.
