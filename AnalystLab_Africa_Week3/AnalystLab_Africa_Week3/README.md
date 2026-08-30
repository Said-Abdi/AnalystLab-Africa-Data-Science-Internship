# Heart Disease Prediction — AnalystLab Africa Data Science Internship

## Project Overview

This repository documents an end-to-end data science project for AnalystLab Africa Consulting, progressing from initial exploratory analysis (Week 1) through data cleaning and preprocessing (Week 2) to advanced statistical analysis and feature engineering (Week 3), in preparation for predictive modelling (Week 4).

## Business Problem

A healthcare provider wants to identify patients at elevated risk of heart disease earlier, to support clinical screening and intervention decisions.

## Objective

Build a clean, statistically validated, feature-rich dataset that can support a reliable predictive model for classifying patients as likely / unlikely to have heart disease.

## Dataset

918 patient records with clinical and exercise-stress-test measurements. Target variable: `HeartDisease` (binary). Source data structure is consistent with the Kaggle "Heart Failure Prediction" dataset referenced in the Week 2 assignment brief.

> **Note on project history:** Only the raw, cleaned, and Week 2 ML-ready CSV files were available when Week 3 began — no Week 1/2 notebooks or written reports were supplied. Week 3's account of prior work (see `docs/Project_Continuity_Summary.md`) was reconstructed by directly inspecting and diffing those three files, and is flagged as such throughout the documentation rather than presented as if copied from original reports.

## Week 1 → Week 2 → Week 3 Progression

- **Week 1** (reconstructed from data inspection, not an original report): initial exploration of the raw dataset; identified 172 rows with a disguised-missing `Cholesterol` value (0) and 1 row with a disguised-missing `RestingBP` value (0).
- **Week 2**: cleaned the dataset (`data/processed/heart_cleaned.csv`) by imputing those disguised-missing values, and produced an ML-ready encoded/scaled version (`data/processed/heart_ml_ready_week2.csv`) including two engineered features (`AgeGroup`, `CholesterolCategory`).
- **Week 3** (this stage): advanced EDA, five statistical hypothesis tests, four new engineered features, full feature evaluation (correlation, multicollinearity, mutual information, preliminary feature importance), an explicit data leakage investigation, and a final modelling dataset ready for Week 4.

## Technologies / Libraries

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, scikit-learn, Jupyter. See `requirements.txt`.

## Advanced EDA

13 visualizations covering numerical distributions, categorical frequencies, bivariate relationships (numerical-numerical, numerical-categorical, categorical-categorical), and multivariate analysis (correlation heatmap, pairplot, grouped/pivot summaries). Full detail in `notebooks/Week3_Advanced_Analysis.ipynb`.

## Statistical Analysis

Five hypothesis tests were run, chosen based on variable type and distribution shape:
1. Mann-Whitney U — MaxHR by HeartDisease (p ≈ 1.5×10⁻³⁴)
2. Mann-Whitney U — Oldpeak by HeartDisease (p ≈ 6.8×10⁻³⁷)
3. Chi-Square — ChestPainType vs HeartDisease (p ≈ 8.1×10⁻⁵⁸)
4. Chi-Square — ExerciseAngina vs HeartDisease (p ≈ 2.9×10⁻⁵⁰)
5. Spearman correlation — Age vs MaxHR (ρ ≈ -0.365, p ≈ 2.6×10⁻³⁰)

All five were statistically significant at α = 0.05. Full write-up with hypotheses, assumptions, and business implications in `docs/Statistical_Analysis_Summary.md`.

## Feature Engineering

Four new features, each motivated by a specific EDA or statistical finding:
- `HR_Reserve_Pct` — age-adjusted heart rate reserve (ratio feature)
- `Exercise_Stress_Score` — composite exercise-stress risk count (interaction feature; the strongest predictor identified in this project)
- `BP_Category` — clinical blood pressure category (bin)
- `Oldpeak_Severity` — clinical ST-depression severity band (bin)

Full documentation in `docs/Feature_Engineering_Documentation.md`.

## Feature Evaluation

All original and engineered features were evaluated via correlation, VIF (multicollinearity), mutual information, and preliminary Random Forest importance. No features were removed; every retain/flag decision is individually justified in `docs/Feature_Evaluation_and_Selection_Summary.md`. One meaningful multicollinearity issue was identified and documented as a modelling constraint (not resolved by deletion): `HR_Reserve_Pct` should not be combined with both `Age` and `MaxHR` in a linear model.

## Final Modelling Dataset

`data/processed/final_modelling_dataset.csv` — 918 rows, 23 columns, zero missing values, zero duplicates. Fully documented in `docs/Updated_Data_Dictionary.md`.

## Key Findings

- Chest pain type, exercise-induced angina, ST slope, max heart rate, and ST depression (Oldpeak) are all strongly, statistically significantly associated with heart disease.
- The engineered `Exercise_Stress_Score` is the single strongest predictor found, with a near dose-response relationship to diagnosis (10.7% → 92.5% disease rate across its 0–3 range).
- Resting blood pressure and cholesterol are comparatively weak individual predictors in this dataset.
- **A data leakage issue was identified**: Week 2 imputed 172 missing `Cholesterol` values using medians grouped by the target variable itself, which should be resolved before Week 4 model training. Full detail in `docs/Feature_Evaluation_and_Selection_Summary.md` and notebook Section 9.

## Business Recommendations

See `reports/Business_Insights_and_Recommendations_Report.md` for the full report, including recommendations, limitations, and next steps.

## Project Structure

```
AnalystLab_Africa_Week3/
├── data/
│   ├── raw/
│   │   └── heart.csv                              # Original Week 1 raw data
│   └── processed/
│       ├── heart_cleaned.csv                      # Week 2 cleaned data
│       ├── heart_ml_ready_week2.csv                # Week 2 ML-ready (encoded/scaled) data
│       └── final_modelling_dataset.csv             # Week 3 final output for Week 4
├── notebooks/
│   └── Week3_Advanced_Analysis.ipynb
├── src/
├── docs/
│   ├── Project_Continuity_Summary.md
│   ├── Statistical_Analysis_Summary.md
│   ├── Feature_Engineering_Documentation.md
│   ├── Feature_Evaluation_and_Selection_Summary.md
│   └── Updated_Data_Dictionary.md
├── reports/
│   └── Business_Insights_and_Recommendations_Report.md
├── outputs/                                        # Saved chart images from the notebook
├── README.md
└── requirements.txt
```

## How to Run the Project

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Week3_Advanced_Analysis.ipynb
```

Run all cells top to bottom. The notebook reads from `data/processed/heart_cleaned.csv` and `data/raw/heart.csv`, and writes chart images to `outputs/` and the final dataset to `data/processed/final_modelling_dataset.csv`.

## Week 4 Next Steps

1. Resolve the `Cholesterol` imputation leakage issue (re-impute with a target-agnostic method, or run a sensitivity check).
2. Apply feature scaling appropriate to the chosen Week 4 algorithm(s) — Week 3 deliberately left numeric features unscaled.
3. Respect the documented multicollinearity constraint on `HR_Reserve_Pct` if using linear/logistic regression.
4. Evaluate models using precision, recall, and AUC in addition to accuracy, given the clinical screening context.


## 📊 Project Visualizations & Analysis

### 1. Numerical Distributions
Histograms and Kernel Density Estimation (KDE) plots showing the distributions and central tendencies of continuous numerical features.

![Numerical Distributions](outputs/01_numerical_distributions.png)

---

### 2. Violin Plots by Target Variable
Violin plots comparing continuous feature distributions side-by-side against the target variable to highlight data spread.

![Violin Plots by Target](outputs/02_violin_by_target.png)

---

### 3. Boxplots & Outlier Detection
Boxplots used to analyze data quartiles, median values, and identify potential statistical outliers across numerical metrics.

![Boxplots & Outliers](outputs/03_boxplots_outliers.png)

---

### 4. Categorical Feature Frequencies
Bar charts detailing the frequency distributions and counts for all categorical variables in the dataset.

![Categorical Frequencies](outputs/04_categorical_frequencies.png)

---

### 5. Categorical Features vs Target
Grouped/stacked bar plots showcasing how different categorical feature levels correspond to the target variable outcomes.

![Categorical vs Target](outputs/05_categorical_vs_target.png)

---

### 6. Age vs Max Heart Rate Analysis
Scatter plot illustrating the relationship and correlation trend between Age and Maximum Heart Rate (`MaxHR`).

![Age vs MaxHR Scatter Plot](outputs/06_age_vs_maxhr_scatter.png)

---

### 7. Cholesterol Levels by Chest Pain Type
Comparative distribution analysis showing Cholesterol variations across different Chest Pain classifications.

![Cholesterol by Chest Pain](outputs/07_cholesterol_by_chestpain.png)

---

### 8. Sex vs Chest Pain Distribution
Heatmap highlighting the cross-tabulation and joint frequencies between Sex and Chest Pain types.

![Sex vs Chest Pain Heatmap](outputs/08_sex_chestpain_heatmap.png)

---

### 9. Correlation Matrix Heatmap
Comprehensive Pearson correlation heatmap measuring linear relationships and potential multicollinearity among features.

![Correlation Heatmap](outputs/09_correlation_heatmap.png)

---

### 10. Pairplot Matrix
Pairwise feature scatter plots and marginal distributions colored by target status for multi-variable pattern discovery.

![Pairplot Matrix](outputs/10_pairplot.png)

---

### 11. Grouped MaxHR Across Age Bands
Aggregated bar chart displaying mean Maximum Heart Rate across segmented Age Bands.

![MaxHR across Age Bands](outputs/11_grouped_maxhr_agebands.png)

---

### 12. Oldpeak vs ST Slope Pivot Table
Pivot table visualization evaluating `Oldpeak` depression values across different ST Slope categories.

![Oldpeak vs ST Slope Pivot](outputs/12_pivot_oldpeak_stslope.png)

---

### 13. Feature Importance & Model Evaluation
Summary plot evaluating relative feature importance scores and predictive contribution towards the target.

![Feature Evaluation](outputs/13_feature_evaluation.png)