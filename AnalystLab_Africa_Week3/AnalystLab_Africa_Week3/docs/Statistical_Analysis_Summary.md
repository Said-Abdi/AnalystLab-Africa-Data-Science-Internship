# Statistical Analysis Summary

All tests were run on `data/processed/heart_cleaned.csv` (918 records). Test selection was based on variable type, distribution shape (checked via Shapiro-Wilk and skewness), and the business question each test addresses — not a fixed template applied blindly. Full code and outputs are in `notebooks/Week3_Advanced_Analysis.ipynb`, Section 6.

**General note on causality:** All five tests below are observational/cross-sectional. A significant result establishes a statistical association, not a causal effect. This distinction is preserved in every interpretation and business implication below.

---

## Test 1 — Mann-Whitney U Test: Max Heart Rate (MaxHR) by Heart Disease Status

1. **Business/research question:** Do patients with heart disease achieve a lower maximum heart rate during exercise testing than patients without it?
2. **Objective:** Compare the MaxHR distribution between the two `HeartDisease` groups.
3. **H0:** The distribution of MaxHR is the same for patients with and without heart disease.
4. **H1:** The distributions differ.
5. **Method selected:** Mann-Whitney U (non-parametric two-sample test).
6. **Why appropriate:** Shapiro-Wilk testing showed MaxHR fails normality in the no-disease group (p ≈ 6.2×10⁻⁵); a rank-based test avoids relying on a violated normality assumption. Variances were similar (Levene's p = 0.90), but distribution shape still ruled out a standard t-test.
7. **Assumptions checked:** Independent samples (confirmed — one row per patient); ordinal/continuous outcome (confirmed); similar distribution shape between groups for a valid median comparison (approximately met).
8. **Test statistic:** U = 153,089.5
9. **P-value:** p ≈ 1.51 × 10⁻³⁴
10. **Significance level:** α = 0.05
11. **Decision:** p < α → **reject H0**.
12. **Interpretation:** Patients with heart disease reliably achieve a lower maximum heart rate during testing than patients without it (rank-biserial effect size ≈ -0.47, a large effect).
13. **Business implication:** Reduced exercise heart-rate capacity is one of the strongest available signals for flagging a patient for further cardiac evaluation, and should be weighted heavily in a screening workflow.

---

## Test 2 — Mann-Whitney U Test: Oldpeak (ST Depression) by Heart Disease Status

1. **Business/research question:** Is exercise-induced ST depression (Oldpeak) elevated in patients with heart disease?
2. **Objective:** Compare the Oldpeak distribution between the two `HeartDisease` groups.
3. **H0:** The distribution of Oldpeak is the same across groups.
4. **H1:** The distributions differ.
5. **Method selected:** Mann-Whitney U.
6. **Why appropriate:** Oldpeak is strongly right-skewed (skew ≈ 1.02) and fails normality in both groups (Shapiro p < 10⁻¹² for both); Levene's test also indicates unequal variances (p ≈ 8.2×10⁻²⁶), further ruling out a standard t-test.
7. **Assumptions checked:** Independent samples (confirmed); ordinal/continuous outcome (confirmed).
8. **Test statistic:** U = 55,164.0
9. **P-value:** p ≈ 6.77 × 10⁻³⁷
10. **Significance level:** α = 0.05
11. **Decision:** p < α → **reject H0**.
12. **Interpretation:** Oldpeak is materially higher among patients with heart disease (rank-biserial effect size ≈ 0.47, large effect).
13. **Business implication:** Confirms Oldpeak as a high-value, clinically consistent screening variable — its statistical signal aligns with established cardiology use of ST depression as a diagnostic indicator.

---

## Test 3 — Chi-Square Test of Independence: Chest Pain Type vs Heart Disease

1. **Business/research question:** Is the type of chest pain a patient reports associated with their likelihood of having heart disease?
2. **Objective:** Test independence between the categorical variables `ChestPainType` (4 levels) and `HeartDisease`.
3. **H0:** ChestPainType and HeartDisease are independent.
4. **H1:** ChestPainType and HeartDisease are associated.
5. **Method selected:** Chi-Square Test of Independence.
6. **Why appropriate:** Both variables are categorical/nominal; all expected cell counts exceed 5 (the standard threshold for chi-square validity), confirmed in the notebook.
7. **Assumptions checked:** Independent observations (confirmed); expected cell frequencies ≥ 5 (confirmed); categorical data (confirmed).
8. **Test statistic:** χ² = 268.07, df = 3
9. **P-value:** p ≈ 8.08 × 10⁻⁵⁸
10. **Significance level:** α = 0.05
11. **Decision:** p < α → **reject H0**.
12. **Interpretation:** Chest pain type is strongly associated with heart disease status (Cramer's V ≈ 0.54, a strong effect for a 4-category variable). Asymptomatic chest pain (`ASY`) is associated with a ~79% disease rate, versus ~14% for atypical angina (`ATA`).
13. **Business implication:** Chest pain presentation, especially the counter-intuitive "asymptomatic" category, is one of the highest-value intake questions for a screening tool and should be prioritized in any patient-facing triage form.

---

## Test 4 — Chi-Square Test of Independence: Exercise-Induced Angina vs Heart Disease

1. **Business/research question:** Is experiencing angina during exercise associated with heart disease presence?
2. **Objective:** Test independence between `ExerciseAngina` (Y/N) and `HeartDisease`.
3. **H0:** ExerciseAngina and HeartDisease are independent.
4. **H1:** ExerciseAngina and HeartDisease are associated.
5. **Method selected:** Chi-Square Test of Independence.
6. **Why appropriate:** Both variables are binary categorical; expected cell counts all exceed 5.
7. **Assumptions checked:** Independent observations (confirmed); expected frequencies ≥ 5 (confirmed).
8. **Test statistic:** χ² = 222.26, df = 1
9. **P-value:** p ≈ 2.91 × 10⁻⁵⁰
10. **Significance level:** α = 0.05
11. **Decision:** p < α → **reject H0**.
12. **Interpretation:** A strong association exists (Cramer's V ≈ 0.49). Patients reporting exercise-induced angina have an ~85% disease rate versus ~35% for those without.
13. **Business implication:** This is a low-cost, easily self-reported symptom with strong discriminative value — well suited to an initial low-friction screening question before more expensive testing.

---

## Test 5 — Spearman Rank Correlation: Age vs Max Heart Rate

1. **Business/research question:** Does maximum achievable heart rate decline with patient age, and how strong is that relationship in this population?
2. **Objective:** Quantify the monotonic relationship between `Age` and `MaxHR`.
3. **H0:** No monotonic relationship exists between Age and MaxHR (ρ = 0).
4. **H1:** A monotonic relationship exists (ρ ≠ 0).
5. **Method selected:** Spearman's rank correlation.
6. **Why appropriate:** Both variables are continuous; Spearman is robust to the mild non-normality present and does not assume a strictly linear relationship (Pearson's r was also computed as a cross-check: r = -0.382, closely consistent with the Spearman result).
7. **Assumptions checked:** Both variables ordinal/continuous (confirmed); monotonic relationship assumed and visually verified in the notebook's scatter plot (Section 5.3).
8. **Test statistic:** ρ = -0.365
9. **P-value:** p ≈ 2.58 × 10⁻³⁰
10. **Significance level:** α = 0.05
11. **Decision:** p < α → **reject H0**.
12. **Interpretation:** A moderate, statistically robust negative relationship exists — older patients tend to achieve lower maximum heart rates, consistent with known cardiovascular physiology.
13. **Business implication:** Raw MaxHR thresholds may misclassify older patients as "healthy-looking" when in fact their reading is unremarkable for their age. This directly motivated the `HR_Reserve_Pct` (age-adjusted heart rate reserve) engineered feature — see `Feature_Engineering_Documentation.md`.
