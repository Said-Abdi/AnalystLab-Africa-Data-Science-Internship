# Project Continuity Summary

## A Note on Source Materials

This Week 3 continuation was carried out with only three files available from Weeks 1–2: the raw dataset (`heart.csv`), a cleaned dataset (`heart_cleaned.csv`), and a Week 2 ML-ready encoded/scaled dataset (`heart_ml_ready_week2.csv`). **No Week 1 notebook, Week 2 notebook, README, data dictionary, or written business/preprocessing reports were provided.**

To avoid fabricating a project history, the summary below is built by **directly inspecting and diffing the three CSV files** rather than by referencing documents that don't exist. Where a claim below is inferred from the data (rather than stated in a written report), this is noted. If the original Week 1/2 notebooks or reports become available, this summary should be revisited and corrected against them.

---

## Business Problem

AnalystLab Africa Consulting has been engaged to help a healthcare provider improve early identification of patients at risk of heart disease, so that clinical screening and intervention can happen sooner. This is based on the Week 2 assignment brief's stated objective for the Heart Disease Prediction dataset option ("prepare the dataset for predicting whether a patient is likely to develop heart disease").

## Main Project Objective

Build a clean, well-understood, analysis-ready dataset that can support a predictive model (Week 4) for classifying patients as likely / unlikely to have heart disease, based on clinical and exercise-test measurements.

## Target Variable

`HeartDisease` — binary (1 = disease present, 0 = absent). Confirmed present and binary-valued in all three supplied files.

## Dataset

918 patient records, 12 original columns: `Age`, `Sex`, `ChestPainType`, `RestingBP`, `Cholesterol`, `FastingBS`, `RestingECG`, `MaxHR`, `ExerciseAngina`, `Oldpeak`, `ST_Slope`, `HeartDisease`. This matches the structure of the well-known Kaggle "Heart Failure Prediction" dataset referenced in the Week 2 brief.

## Week 1 Key Findings (inferred)

No Week 1 notebook or report was supplied, so specific Week 1 narrative findings (e.g. which visualizations were produced, what conclusions were drawn) **cannot be reconstructed and are not claimed here.** What can be established directly from the raw file:

- The dataset has no duplicate rows.
- No column is entirely missing or empty.
- The target classes are reasonably balanced (55.3% disease / 44.7% no disease), so class imbalance was likely not flagged as a major Week 1 concern.

## Week 1 Data-Quality Issues (identified directly from `heart.csv`)

- **172 of 918 rows (18.7%) have `Cholesterol = 0`**, which is not a physiologically valid reading — a disguised missing value rather than a true measurement.
- **1 row has `RestingBP = 0`**, similarly implausible and a disguised missing value.
- No other columns contain zero, negative, or otherwise implausible values on inspection.

## Week 2 Cleaning / Preprocessing Actions (determined by diffing `heart.csv` against `heart_cleaned.csv`)

- The 172 zero-`Cholesterol` values were replaced with a **median imputation grouped by `HeartDisease`** (231.5 for the no-disease group, 246.0 for the disease group) — confirmed by cross-referencing the imputed values against these group medians.
- The single zero-`RestingBP` value was replaced with a value close to the dataset-wide mean (≈132–133).
- No rows were removed; row count is unchanged (918 → 918).
- No columns were dropped between raw and cleaned.

**Important flag carried into Week 3:** imputing `Cholesterol` using the target variable's group medians introduces a target-leakage risk. This is investigated formally in `Feature_Evaluation_and_Selection_Summary.md` and Section 9 of the Week 3 notebook, and should be resolved before Week 4 model training.

Separately, the Week 2 ML-ready file (`heart_ml_ready_week2.csv`) shows that Week 2 also:
- Standard-scaled all numeric features (mean ≈ 0, std ≈ 1).
- One-hot encoded `ChestPainType`, `RestingECG`, `ST_Slope`.
- Binary-encoded `Sex`, `ExerciseAngina`, `FastingBS`.
- Created two engineered features: `AgeGroup` (bins: 40-50, 50-60, Over60, with Under-40 as the implicit reference category) and `CholesterolCategory` (bins: Borderline, High, with a Normal reference category).

## Remaining Analytical Questions Carried Into Week 3

1. Which individual variables are *statistically* (not just visually) associated with heart disease, and how strong are those associations?
2. Does the target-informed Cholesterol imputation meaningfully bias any downstream analysis?
3. Are there further meaningful features (beyond Week 2's `AgeGroup`/`CholesterolCategory`) that domain knowledge supports?
4. Is there multicollinearity or redundancy among the original or engineered features that should inform Week 4 model choice?
5. Is the dataset genuinely ready for predictive modelling, or are there caveats that must travel with it into Week 4?

## How Week 3 Builds on Weeks 1–2

Week 3 works from `heart_cleaned.csv` (the pre-encoding cleaned dataset) rather than the Week 2 ML-ready file, so that advanced EDA and statistical tests can operate on human-readable categorical values. It performs deeper distributional, bivariate, and multivariate analysis; runs five formal hypothesis tests; engineers four new, evidence-motivated features distinct from Week 2's; evaluates all features (original and engineered) for redundancy, multicollinearity, and predictive value; explicitly investigates data leakage (surfacing the Cholesterol imputation issue); and produces a final modelling dataset and documentation set ready for Week 4.
