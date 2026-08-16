# AnalystLab Africa — Week 2: Feature Engineering & Data Preprocessing for Machine Learning

**Programme:** Data Science Internship
**Track:** Feature Engineering & Data Preprocessing for Machine Learning
**Dataset:** [Heart Disease Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) (fedesoriano, Kaggle)

## Project Overview

This project prepares the Heart Disease Prediction dataset for machine
learning, following AnalystLab Africa's Week 2 assignment brief. It covers
data inspection, cleaning, feature engineering, encoding, scaling, outlier
treatment, feature selection, and export of a final ML-ready dataset — with
every decision documented and justified.

**Business objective:** predict whether a patient is likely to have heart
disease (`HeartDisease`: 1 = yes, 0 = no), based on 11 clinical and
demographic features, to support earlier and more consistent risk
identification for a healthcare client.

## Repository Structure

```
.
├── README.md
├── notebook/
│   └── week2_heart_disease_preprocessing.ipynb   # Full, executed analysis notebook
├── data/
│   ├── heart.csv                                 # Original raw dataset
│   ├── heart_cleaned.csv                          # Cleaned dataset (pre-encoding/scaling)
│   └── heart_ml_ready.csv                         # Final machine-learning-ready dataset
├── reports/
│   ├── Business_Understanding_Report.docx
│   └── Data_Preprocessing_Report.docx
└── images/
    ├── 01_target_distribution.png
    ├── 02_age_distribution.png
    ├── 03_boxplots_before_cleaning.png
    ├── 04_categorical_counts.png
    ├── 05_agegroup_vs_target.png
    ├── 06_boxplots_after_cleaning.png
    ├── 07_correlation_heatmap.png
    ├── 08_feature_importance.png
    └── 09_pairplot.png
```

## Visualizations & Exploratory Analysis

In this section, all generated exploratory data analysis (EDA) plots and feature engineering visual outputs are presented along with key analytical insights.

---

### 1. Target Variable Distribution
![Target Distribution](images/01_target_distribution.png)
* **Description:** Visualizes the class balance of the target variable (`HeartDisease`).
* **Key Insight:** Shows the prevalence of heart disease presence (1) versus absence (0) across the dataset, ensuring no severe class imbalance issues prior to model training.

---

### 2. Age Distribution & Demographics
![Age Distribution](images/02_age_distribution.png)
* **Description:** Histogram and KDE plot displaying the distribution of patient ages.
* **Key Insight:** Demonstrates the age spread of patients, highlighting the highest density around middle-aged to older demographics where heart failure risk increases.

---

### 3. Outlier Detection (Before Cleaning)
![Boxplots Before Cleaning](images/03_boxplots_before_cleaning.png)
* **Description:** Boxplots of continuous numeric variables (`RestingBP`, `Cholesterol`, `MaxHR`, `Oldpeak`) before preprocessing.
* **Key Insight:** Identifies extreme outliers and anomalous values (e.g., zero cholesterol readings or extreme blood pressure spikes) that require treatment or capping.

---

### 4. Categorical Feature Distributions
![Categorical Features Count Plot](images/04_categorical_counts.png)
* **Description:** Count plots across categorical features including `Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, and `ST_Slope`.
* **Key Insight:** Highlights dominant categorical sub-groups, aiding decisions on One-Hot Encoding versus Ordinal Encoding strategies.

---

### 5. Age Group vs. Heart Disease Status
![Age Group vs Target](images/05_agegroup_vs_target.png)
* **Description:** Bivariate bar chart comparing engineered `AgeGroup` bins against heart disease prevalence.
* **Key Insight:** Clearly illustrates the positive relationship between advancing age categories and an increase in heart disease incidence.

---

### 6. Outlier Assessment (After Cleaning & Winsorization)
![Boxplots After Cleaning](images/06_boxplots_after_cleaning.png)
* **Description:** Boxplots of continuous features following IQR-based capping/winsorization and cleaning.
* **Key Insight:** Confirms that extreme outliers have been controlled without loss of sample size, stabilizing feature distributions for machine learning models.

---

### 7. Feature Correlation Heatmap
![Correlation Heatmap](images/07_correlation_heatmap.png)
* **Description:** Heatmap depicting Pearson correlation coefficients across encoded and scaled numeric features.
* **Key Insight:** Uncovers linear dependencies among predictors (e.g., strong positive/negative correlations with target) and screens for potential multicollinearity.

---

### 8. Feature Importance Analysis
![Feature Importance](images/08_feature_importance.png)
* **Description:** Feature importance ranking derived from a Random Forest Classifier baseline.
* **Key Insight:** Highlights top predictive features—such as `ST_Slope`, `ChestPainType`, `ST_Depression (Oldpeak)`, and `MaxHR`—guiding feature selection decisions.

---

### 9. Multi-Feature Pairwise Relationships
![Pair Plot](images/09_pairplot.png)
* **Description:** Pairwise scatter plot matrix showing key continuous variables colored by the target class (`HeartDisease`).
* **Key Insight:** Provides a multi-dimensional view of feature separation and clustering behavior between healthy patients and those diagnosed with heart disease.

## How to Run

1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
   ```
2. Open the notebook:
   ```bash
   jupyter notebook notebook/week2_heart_disease_preprocessing.ipynb
   ```
3. Run all cells top to bottom. The notebook reads `../data/heart.csv` and
   writes `../data/heart_cleaned.csv`, `../data/heart_ml_ready.csv`, and all
   chart images to `../images/`.

## Preprocessing Pipeline Summary

| Stage | Techniques Used |
|---|---|
| Data cleaning | Disguised missing-value detection (0-values in `RestingBP`/`Cholesterol`), group-median imputation, duplicate removal, dtype correction |
| Feature engineering | `AgeGroup`, `CholesterolCategory` bins, column renames for clarity |
| Encoding | Label Encoding (binary vars), One-Hot Encoding (nominal multi-class vars) |
| Outlier treatment | Boxplot + IQR + Z-score detection, IQR-based winsorization (capping) |
| Feature selection | Correlation heatmap, redundancy check, Random Forest feature importance |
| Scaling | StandardScaler on continuous numeric features |

See `reports/Data_Preprocessing_Report.docx` for the full justification of
every step, and `reports/Business_Understanding_Report.docx` for the
business framing.

## Key Findings

- The strongest predictors of heart disease in this dataset are `ST_Slope`,
  `ChestPainType`, `ST_Depression` (Oldpeak), `MaxHR`, and
  `ExerciseAngina` — consistent with established clinical risk factors.
- No feature pairs showed harmful multicollinearity (|correlation| > 0.75).
- The final dataset has 918 rows, 0 missing values, 0 duplicates, and 20
  fully numeric, scaled/encoded feature columns — ready for classification
  modelling.

## Tools & Libraries

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn ·
Scikit-learn · SciPy

## Author
** Said Abdisalam Ali ** 
Junior Data Scientist, AnalystLab Africa Consulting — Data Science
Internship Programme, Week 2 submission.

`#AnalystLabAfrica`
