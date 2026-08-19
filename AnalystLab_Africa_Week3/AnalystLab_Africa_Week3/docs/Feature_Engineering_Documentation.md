# Feature Engineering Documentation

Four new features were engineered in Week 3, each directly motivated by a finding from the Advanced EDA (notebook Section 5) or Statistical Analysis (Section 6) — not created simply to meet a quota. Week 2's existing engineered features (`AgeGroup`, `CholesterolCategory`, visible in `heart_ml_ready_week2.csv`) were not recreated or duplicated.

---

## 1. `HR_Reserve_Pct` — Age-Adjusted Heart Rate Reserve

1. **Feature name:** `HR_Reserve_Pct`
2. **How it was created:** Computed for every patient from `Age` and `MaxHR`.
3. **Formula/logic:** `HR_Reserve_Pct = (MaxHR / (220 - Age)) * 100`, using the standard age-predicted maximum heart rate formula (220 − Age) from exercise physiology.
4. **Why it was created:** Statistical Test 5 found a moderate negative correlation between Age and MaxHR (ρ ≈ -0.365, p < 0.001). A raw MaxHR reading of, say, 150 bpm means something different for a 30-year-old than a 65-year-old. This feature normalizes MaxHR for age, expressing it as a percentage of the individually expected maximum.
5. **Business meaning:** The percentage of a patient's age-predicted maximum heart rate they actually achieved during testing — a standard, clinically interpretable cardiology metric.
6. **Expected analytical value:** Should better separate disease/no-disease groups than raw MaxHR alone for patients across a wide age range, by removing age as a confound.
7. **Potential modelling value:** Confirmed statistically significant relationship with the target (Mann-Whitney U, p ≈ 9.2 × 10⁻²⁶); mean HR_Reserve_Pct is 87.4% for no-disease patients vs 77.8% for disease patients.
8. **Limitations:** Mathematically derived from `Age` and `MaxHR`, so it is **highly collinear with both** (VIF > 300 when all three appear together in a linear model; see `Feature_Evaluation_and_Selection_Summary.md`). It should not be combined with both parent variables in a linear/logistic model. It is also a population-level approximation (the 220−Age formula has known individual variability) rather than a measured value.

---

## 2. `Exercise_Stress_Score` — Composite Exercise-Stress Risk Score

1. **Feature name:** `Exercise_Stress_Score`
2. **How it was created:** A count (0–3) combining three binary exercise-stress-test indicators that were each individually confirmed as strong, statistically significant predictors in Section 6.
3. **Formula/logic:** `Exercise_Stress_Score = (ExerciseAngina == 'Y') + (ST_Slope in {'Flat','Down'}) + (Oldpeak > 1)`, each condition contributing 0 or 1 to the total.
4. **Why it was created:** Chi-square tests (Tests 3–4) and the Oldpeak comparison (Test 2) each independently showed strong, large-effect-size associations with heart disease. Rather than assume these three signals act independently, this feature tests whether the *combination* of exercise-related risk markers has additive/interaction value.
5. **Business meaning:** A simple 0–3 count of how many major exercise-stress-test warning signs a patient exhibits — a candidate for a fast, interpretable bedside risk indicator.
6. **Expected analytical value:** A monotonic, near dose-response relationship with the target: disease rate rises from 10.7% at score 0 to 61.3% at score 1, 78.9% at score 2, and 92.5% at score 3.
7. **Potential modelling value:** This is the highest-ranked feature by both mutual information and preliminary Random Forest importance (Section 8 of the notebook) — the strongest predictor evaluated in this project.
8. **Limitations:** Because it is built from `ExerciseAngina`, `ST_Slope`, and `Oldpeak`, it is correlated with each of them individually (notably r ≈ 0.72 with `Oldpeak`) — a modelling algorithm using both the composite and its components should be evaluated for redundancy (see feature evaluation summary). It also uses a somewhat arbitrary `Oldpeak > 1` cut point rather than a clinically standardized threshold, which should be revisited if a domain expert is available.

---

## 3. `BP_Category` — Clinical Blood Pressure Category

1. **Feature name:** `BP_Category`
2. **How it was created:** Binned from `RestingBP` using standard clinical blood-pressure thresholds rather than data-driven quantiles, so the bins are clinically meaningful and interpretable to a non-technical audience.
3. **Formula/logic:** `Normal` (< 120), `Elevated` (120–129), `Hypertension_Stage1` (130–139), `Hypertension_Stage2` (≥ 140).
4. **Why it was created:** To translate a continuous clinical measurement into standard, recognizable risk categories that clinicians and business stakeholders already use.
5. **Business meaning:** A patient's blood-pressure risk tier by standard clinical convention.
6. **Expected analytical value:** Provides an interpretable summary for reporting purposes.
7. **Potential modelling value:** Low in the current dataset — disease rate is fairly flat across categories (49.5%–62.7%), and this feature shows the lowest mutual information with the target of all features evaluated (≈ 0.007). This is reported honestly as a limited-value finding rather than overstated.
8. **Limitations:** RestingBP itself is a comparatively weak individual predictor in this dataset (Pearson r with target ≈ 0.12); binning does not add signal that isn't already weak in the source variable. Retained for clinical interpretability, not for its discriminative power.

---

## 4. `Oldpeak_Severity` — Clinical ST-Depression Severity Band

1. **Feature name:** `Oldpeak_Severity`
2. **How it was created:** Binned from the continuous `Oldpeak` (ST depression) measurement into clinically meaningful severity bands.
3. **Formula/logic:** `None` (Oldpeak ≤ 0), `Mild` (0 < Oldpeak ≤ 1), `Moderate_Severe` (Oldpeak > 1).
4. **Why it was created:** `Oldpeak` was confirmed as one of the strongest individual predictors (Test 2). A severity-band version supports clearer stakeholder communication ("moderate-to-severe ST depression" vs. a raw numeric value) without discarding the underlying continuous feature.
5. **Business meaning:** A simple severity label for exercise-induced ST depression, usable in dashboards and non-technical reporting.
6. **Expected analytical value:** Disease rate rises from 34.9% (`None`) to 51.9% (`Mild`) to 80.8% (`Moderate_Severe`) — a clear, business-readable gradient.
7. **Potential modelling value:** Moderate; mutual information (≈ 0.088) is lower than the continuous `Oldpeak` it's derived from (≈ 0.128), confirming some information loss from binning, as expected.
8. **Limitations:** Should not replace continuous `Oldpeak` in a predictive model (it carries less information), and the bin edges (0 and 1) are reasonable but not drawn from a single authoritative clinical guideline — flagged for review if a domain expert becomes available.
