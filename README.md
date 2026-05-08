# Heart Disease Prediction

Cardiovascular risk classification on the **UCI Heart Disease dataset** (303 patients, 13 clinical features). Compares Random Forest and Logistic Regression with best-subset variable selection.

> Team project — Manas Acharya & Jenisha Shrestha. University of Colorado Boulder.

## Result

| Model | Approach | Misclassification |
|---|---|---:|
| Logistic Regression | Best-subset selection (7 vars), 80/20 holdout | **0.152** |
| Random Forest | 500 trees, 10-fold CV | (cross-validated, see report) |

Logistic Regression with the selected subset (`ca`, `cp`, `exang`, `fbs`, `oldpeak`, `slope`, `thal`) was the most promising — comparable performance to Random Forest while remaining interpretable.

## Approach

1. **Preprocessing** — convert the multi-class `target` to binary (`1` = ≥ 50% diameter narrowing in any major vessel; `0` = otherwise). Drop NAs.
2. **EDA** — distributions for age, sex, target; correlations with cholesterol, oldpeak, resting BP.
3. **Random Forest baseline** — 500 trees on all features, 10-fold cross-validated error rate, ROC + AUC.
4. **Variable importance** — Random Forest's `varImpPlot` and `vip` rankings.
5. **Best-subset selection** (`leaps::regsubsets`) — adjusted R² peaks at 7 variables: `ca`, `cp`, `exang`, `fbs`, `oldpeak`, `slope`, `thal`.
6. **Final logistic model** — fit on the 7-var subset, evaluated via 10-fold CV and an 80/20 holdout, with confusion matrix, ROC, FNR/FPR, McFadden's pseudo-R², and deviance comparison against the null model.

## Files

- `heart_disease_analysis.Rmd` — full analysis (knit to PDF)
- `heart_disease.csv` — UCI dataset (303 rows, 14 columns)
- `heart_disease_report.pdf` — pre-rendered report (skim without running)

## How to run

```r
install.packages(c(
  "tidyverse", "caret", "MASS", "ggplot2", "dplyr",
  "pROC", "randomForest", "vip", "leaps", "ROCR",
  "knitr", "tinytex"
))
rmarkdown::render("heart_disease_analysis.Rmd")
```

## Data source

UCI Machine Learning Repository — Heart Disease dataset (Cleveland Clinic):
https://archive.ics.uci.edu/dataset/45/heart+disease

Features: `age`, `sex`, `cp` (chest pain type), `trestbps` (resting BP), `chol`, `fbs` (fasting blood sugar), `restecg`, `thalach` (max heart rate), `exang` (exercise-induced angina), `oldpeak`, `slope`, `ca` (vessels colored by fluoroscopy), `thal`.
