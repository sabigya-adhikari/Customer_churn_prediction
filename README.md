# Customer Churn Project

This repository contains a notebook-based machine learning project to predict customer churn.

## Objective

The goal is to predict whether a customer is likely to churn (`Churn Value = 1`) or stay (`Churn Value = 0`) and to understand the key churn drivers.

## Project structure

- `customer_churn.ipynb` - complete workflow from data loading to explainability
- `data/churn.xlsx` - main input dataset used by the notebook
- `.gitignore` - excludes local/cache/editor artifacts from version control

## Workflow in the notebook

1. **Import libraries**
   - Data and visualization: `pandas`, `numpy`, `seaborn`, `matplotlib`, `plotly`
   - ML: `scikit-learn`, `imblearn`, `xgboost`, `shap`

2. **Load data**
   - Reads dataset from `data/churn.xlsx`

3. **Data cleaning**
   - Checks missing values and duplicates
   - Drops heavily missing column: `Churn Reason`

4. **EDA and visualization**
   - Class distribution (retained vs churned)
   - Churn rates across service, contract, and payment categories
   - Geo-level churn exploration using latitude/longitude/city

5. **Feature engineering**
   - Drops non-modeling columns (IDs/metadata)
   - Creates:
     - `Total Services`
     - `Tenure Group` (bucketed customer tenure)
     - `Internet Acess` (binary internet availability feature)

6. **Preprocessing**
   - One-hot encoding for categorical features (`pd.get_dummies`)
   - Train/test split (`80/20`)
   - Standard scaling of numeric features
   - Class balancing with `SMOTE` on training data

7. **Model training and tuning**
   - Model: `XGBClassifier`
   - Hyperparameter search: `GridSearchCV` with 5-fold cross-validation
   - Retrain final model using selected parameters

8. **Evaluation**
   - Test accuracy: ~0.73
   - Classification report shows stronger recall for churn class (class 1), meaning the model catches many churners but with moderate precision.

9. **Explainability**
   - SHAP used for model interpretation and feature-impact analysis.

## Current results snapshot

- Test score: `0.7331`
- Train score: `0.7432`
- Churn class (1): Precision `0.52`, Recall `0.84`, F1 `0.64`

## `.gitignore`

The `.gitignore` currently excludes:

- Python cache and bytecode files
- Virtual environment folders
- Jupyter checkpoint files
- Editor/system-specific files
