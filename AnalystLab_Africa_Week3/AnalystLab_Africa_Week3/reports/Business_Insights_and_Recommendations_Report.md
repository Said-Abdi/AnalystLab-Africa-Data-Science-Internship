# Business Insights and Recommendations Report
### AnalystLab Africa Consulting — Heart Disease Prediction Project
### Week 3: Advanced Data Analysis, Statistical Validation & Feature Engineering

---

## Executive Summary

AnalystLab Africa Consulting is helping a healthcare provider improve early identification of patients at risk of heart disease, so that clinical screening and intervention can happen earlier. This report summarizes Week 3's advanced analysis of a 918-patient clinical dataset, building on the cleaned dataset produced in Week 2.

The most important findings are: (1) five formally tested variables — chest pain type, exercise-induced angina, ST slope, maximum heart rate, and ST depression (Oldpeak) — are all strongly and statistically significantly associated with heart disease presence; (2) combining several of these into a single composite score produces the single strongest predictive signal found in this analysis; and (3) a data-quality issue from Week 2's cleaning process (target-informed imputation of cholesterol) needs to be resolved before the dataset is used for Week 4 predictive modelling.

## Key Analytical Findings

**Strong, validated predictors.** Five hypothesis tests (detailed in `Statistical_Analysis_Summary.md`) confirmed statistically significant associations, each with p < 0.001 and moderate-to-large effect sizes:
- Patients with heart disease achieve a materially lower maximum heart rate during exercise testing.
- Patients with heart disease show materially higher ST depression (Oldpeak) during exercise.
- Chest pain type is strongly associated with diagnosis — counter-intuitively, patients reporting "asymptomatic" chest pain have the *highest* disease rate (~79%), far above patients reporting atypical angina (~14%).
- Exercise-induced angina is strongly associated with diagnosis (~85% disease rate when present, vs ~35% when absent).
- Age and maximum heart rate are moderately negatively correlated, as expected physiologically — this motivated an age-adjusted feature (see below).

**The strongest signal came from combining variables, not any single one.** A new composite "Exercise Stress Score" — counting how many of three exercise-related warning signs a patient shows — produced a near-perfect dose-response relationship with diagnosis: 10.7% disease rate at score 0, rising to 92.5% at score 3. This was confirmed as the top-ranked feature by two independent statistical methods (mutual information and preliminary feature importance).

**Weaker-than-expected predictors.** Resting blood pressure and cholesterol showed comparatively weak individual statistical relationships with the target in this dataset. This is reported as an honest, evidence-based finding rather than assumed — both remain in the dataset as standard, low-cost clinical measurements, but should not be over-weighted in stakeholder expectations.

**A data-quality issue requiring attention.** Investigating the Week 2 cleaning process revealed that missing cholesterol values (18.7% of the dataset) were imputed using a method that referenced the diagnosis outcome itself. This means, for those patients, cholesterol partially reflects their diagnosis rather than being a fully independent measurement — a data leakage risk that must be addressed before predictive modelling.

## Business Implications

For a clinical screening context, the findings suggest prioritizing **easily collected, high-signal variables** — chest pain type and exercise-induced angina in particular — as first-line questions, since they are inexpensive to gather and carry strong discriminative power. The composite Exercise Stress Score suggests that a simple, transparent point-based tool (not necessarily a full machine-learning model) could already provide meaningful, interpretable risk stratification for early triage — a useful complement to, not necessarily a replacement for, a Week 4 ML model.

The identified data leakage issue has real business consequences if left unresolved: a model trained on the current cholesterol values could appear more accurate than it would be in real-world deployment, because that column partly "knows" the answer for a fifth of patients. This must be flagged to any technical stakeholder before the model is used to inform actual clinical decisions.

## Recommendations

1. **Prioritize chest pain type, exercise-induced angina, ST slope, max heart rate, and ST depression** as core variables in both the Week 4 model and any interim clinical screening tool — each was independently validated with strong statistical evidence.
2. **Pilot the Exercise Stress Score as a simple, interpretable pre-screening indicator**, given its strong, near-monotonic relationship with diagnosis and its ease of calculation from three already-collected fields.
3. **Resolve the cholesterol imputation leakage issue before Week 4 model training** — either re-impute the affected 172 records using a method that does not reference the diagnosis outcome, or explicitly test model performance with and without those records to quantify the practical impact.
4. **Treat resting blood pressure and cholesterol as supporting, not primary, screening variables** based on current statistical evidence, while continuing to collect them as standard practice.
5. **Carry forward the multicollinearity note on the age-adjusted heart rate feature** — it should not be combined with both age and raw max heart rate in a linear/logistic model in Week 4, though it remains safe and useful in tree-based models.

## Dataset Limitations

- **Sample size:** 918 patients is a workable but modest sample for a clinical prediction task; findings should be validated on a larger or external sample before deployment.
- **Data quality:** The cholesterol imputation issue described above is the most significant limitation identified and directly affects ~19% of records.
- **Missing information:** The dataset contains no information on medication history, family history, lifestyle factors (diet, exercise habits outside the test), or socioeconomic variables that are known to influence cardiovascular risk — the model can only be as good as the variables available.
- **Potential bias:** The dataset's demographic composition (proportion by sex, age range, and source population) is not fully documented in the materials available for this project; any model built on it should be validated for fairness and performance across relevant subgroups before clinical use.
- **Generalisation:** Thresholds and relationships found here (e.g. the exact disease rates by category) reflect this specific dataset and should not be assumed to transfer unchanged to a different patient population without re-validation.

## Next Steps

The final modelling dataset (`data/processed/final_modelling_dataset.csv`) is ready to serve as the foundation for **Week 4: Machine Learning Model Development, Evaluation & Business Recommendations**. Before model training begins, Week 4 should: (1) resolve the cholesterol leakage issue flagged above; (2) apply feature scaling appropriate to the chosen algorithm(s), since Week 3 deliberately left numeric features unscaled; (3) respect the documented multicollinearity constraint on the age-adjusted heart rate feature if using linear or logistic regression; and (4) evaluate model performance using precision, recall, and AUC in addition to accuracy, given the clinical screening context where a missed diagnosis (false negative) carries real cost.
