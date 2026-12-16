# Patient Flow Analysis – CHU de Lille

*Analyse des flux patients aux urgences – projet académique (Master MIAS, Centrale Lille / Université de Lille)*

Analysis of adult emergency-department (*Services des Urgences Adultes*) patient flow with Python and machine learning: data cleaning, exploratory analysis, forecasting of daily arrivals, and classification of prolonged treatment duration.

> **Data:** the hospital data used in this project is **not included** in the repository (confidential data). The notebook reads a local Excel file (`BD_2016_2020_TableauDynamique (1).xlsx`) and a cleaned CSV (`df_clean.csv`), which are not published here.

## Repository contents
| File | Description |
|---|---|
| `filrougeGROUP FINAL.ipynb` | Jupyter notebook (Python 3) with the full analysis |
| `README.md` | This file |
| `LICENSE` | MIT License |

## Dataset
- Source sheet: *« Extraction juin 2016 juin 2020 »* – all visits to the adult emergency department over four years
- 336,253 rows × 41 columns in the raw sheet; 62 columns in the cleaned dataset after feature creation
- Time-based, clinical and orientation variables (arrival date/time, age, vital signs, CCMU, arrival mode, orientation…)

## Notebook structure
1. **Loading and exploration** – sheet selection, structure, missing values, duplicates, outliers
2. **Cleaning** – deliberately minimal and targeted: removal of impossible values (e.g. one implausible age, negative durations), physiologically implausible vital signs set to missing, durations bounded with clinically plausible thresholds; missing values kept when they reflect emergency-department reality; COVID-19 drop in visits in early 2020 identified
3. **Exploratory analysis** – arrivals by hour of day (low between 2 a.m. and 6 a.m., peak between 10 a.m. and 3 p.m.), by day, month and year
4. **Daily arrival forecasting** – daily time series of 1,169 days; Random Forest regressor tuned with GridSearchCV (5-fold cross-validation), using calendar variables (day of week, month, year) and history variables (lag_1, lag_7, rolling_7); test MAE ≈ 15.15 patients, test R² ≈ 0.595; error and feature-importance analysis (linear regression and KNN were also tried, as noted in the notebook)
5. **Prolonged treatment classification** – treatment duration = time between exit and first care, split into short (< 3 h) and long (≥ 3 h); Gradient Boosting classifier tuned with GridSearchCV, and a multilayer perceptron (deep learning); evaluation with accuracy, precision, recall, F1-score and ROC AUC, threshold analysis (0.5 and 0.3), ROC / precision-recall curves, calibration curves and learning curves

## Tools
Python · pandas · NumPy · Matplotlib · scikit-learn (RandomForestRegressor, GradientBoostingClassifier, GridSearchCV) · deep learning (multilayer perceptron) · Jupyter

## Related CV description
On the CV, this project is presented as: *« Analyse des flux patients – CHU de Lille : cartographie d'un processus, identification des goulots d'étranglement, indicateurs de suivi. »*

## Author
Zineb Ahmidou
