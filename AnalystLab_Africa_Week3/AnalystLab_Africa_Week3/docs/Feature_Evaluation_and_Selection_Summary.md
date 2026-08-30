# Feature Evaluation and Selection Summary

This document evaluates all **original** and **engineered** features using correlation, multicollinearity (VIF), mutual information, and preliminary Random Forest importance. Per the assignment brief, features were **not** removed automatically for being correlated — every decision below is individually justified. Full computation is in `notebooks/Week3_Advanced_Analysis.ipynb`, Section 8.

## Methods Used

| Method | Purpose |
|---|---|
| Pearson correlation with target | Linear relationship strength (numeric features) |
| VIF (Variance Inflation Factor) | Multicollinearity among numeric predictors |
| Mutual Information | Captures linear + non-linear relationships with target, works across variable types |
| Preliminary Random Forest importance | Cross-check against a model-based, non-linear importance measure (not the Week 4 model itself — for evaluation only) |
| Domain/business knowledge | Sanity-check statistical findings against clinical plausibility |

## Correlation with Target (Numerical Features)

| Feature | Pearson r with HeartDisease |
|---|---|
| Exercise_Stress_Score (engineered) | 0.639 |
| Oldpeak | 0.404 |
| MaxHR | -0.400 |
| HR_Reserve_Pct (engineered) | -0.335 |
| Age | 0.282 |
| RestingBP | 0.118 |
| Cholesterol | 0.104 |

## Multicollinearity (VIF)

- **Original numeric features alone** (`Age`, `RestingBP`, `Cholesterol`, `MaxHR`, `Oldpeak`): all VIF values ≈ 1.0–1.3. **No multicollinearity concern.**
- **Adding `HR_Reserve_Pct`**: VIF for `MaxHR` rises to ≈ 434 and for `HR_Reserve_Pct` to ≈ 373 (r = 0.95 between them) — expected, since `HR_Reserve_Pct` is a direct mathematical function of `MaxHR` and `Age`.

## Mutual Information with Target (ranked, all features)

| Rank | Feature | MI |
|---|---|---|
| 1 | Exercise_Stress_Score (engineered) | 0.252 |
| 2 | ST_Slope | 0.207 |
| 3 | ChestPainType | 0.156 |
| 4 | ExerciseAngina | 0.132 |
| 5 | Oldpeak | 0.128 |
| 6 | Cholesterol | 0.125 |
| 7 | MaxHR | 0.102 |
| 8 | Oldpeak_Severity (engineered) | 0.088 |
| 9 | Age | 0.071 |
| 10 | HR_Reserve_Pct (engineered) | 0.049 |
| 11 | Sex | 0.047 |
| 12 | FastingBS | 0.038 |
| 13 | RestingBP | 0.031 |
| 14 | BP_Category (engineered) | 0.007 |
| 15 | RestingECG | 0.006 |

(Preliminary Random Forest importance produced a consistent ranking, with `ST_Slope` and `Exercise_Stress_Score` as the top two features — see notebook Section 8.4.)

---

## Per-Feature Decisions

| Feature | Evaluation Method | Evidence | Decision | Justification |
|---|---|---|---|---|
| `Age` | Correlation, MI, VIF | r=0.28 with target; VIF≈1.29 (no collinearity among originals) | **Retain** | Established clinical risk factor; moderate independent signal. |
| `Sex` | MI, chi-square-style group comparison | MI≈0.047; disease rate 63% (M) vs 26% (F) | **Retain** | Meaningful group difference despite modest MI; retained on both statistical and domain grounds. |
| `ChestPainType` | Chi-square (Test 3), MI, RF | χ²=268.07, p<0.001; MI=0.156; 3rd-ranked RF importance | **Retain** | One of the strongest categorical predictors identified. |
| `RestingBP` | Correlation, MI | r=0.12; MI=0.031, among the lowest of all features | **Retain, flagged as low-priority** | Weak individual signal in this dataset, but standard, low-cost clinical measurement with no evidence of harm (no leakage, low collinearity); not dropped without stronger justification. |
| `Cholesterol` | Correlation, MI, leakage review | r=0.10; MI=0.125 (moderate); Week 2 imputation used target-informed medians for 172 rows (~19%) | **Retain, with a documented leakage caveat** | See `Statistical_Analysis_Summary.md` Test discussion and the leakage note below — the feature itself is clinically important, but its Week 2 imputation should be revisited before Week 4 model training. |
| `FastingBS` | MI | MI=0.038 | **Retain** | Low but non-trivial signal; standard low-cost clinical flag. |
| `RestingECG` | MI, RF | MI=0.006, lowest of all features | **Retain, flagged as lowest-priority** | No evidence of redundancy or leakage; simply weak in this sample. Recommended as a candidate for exclusion only if Week 4 modelling shows no contribution, not removed pre-emptively. |
| `MaxHR` | Mann-Whitney (Test 1), correlation, VIF | p<0.001, large effect size; r=-0.40; VIF≈1.18 among originals | **Retain** | One of the two strongest numeric predictors; no multicollinearity with other original features. |
| `ExerciseAngina` | Chi-square (Test 4), MI | χ²=222.26, p<0.001; MI=0.132 | **Retain** | Strong, low-cost, easily collected predictor. |
| `Oldpeak` | Mann-Whitney (Test 2), correlation, MI | p<0.001, large effect size; r=0.40; MI=0.128 | **Retain** | Strongest continuous predictor; keep in raw continuous form for modelling (see `Oldpeak_Severity` note below). |
| `ST_Slope` | MI, RF | MI=0.207 (2nd highest); top RF importance | **Retain** | Consistently one of the top two most informative features across every method used. |
| `HR_Reserve_Pct` (engineered) | Correlation, VIF, Mann-Whitney | r=-0.335, p<0.001 vs target; VIF>300 when combined with Age+MaxHR | **Retain, with a modelling constraint** | Adds genuine interpretability and independent statistical significance, but must not be combined with both `Age` and `MaxHR` in a linear/logistic model in Week 4 (tree-based models are unaffected). Not removed, since the assignment explicitly discourages removing a feature for correlation alone, and the redundancy is fully explainable (it's derived from those two features by construction). |
| `Exercise_Stress_Score` (engineered) | Correlation, MI, RF | r=0.639 (highest of any feature); MI=0.252 (highest); top-2 RF importance | **Retain — highest-value feature in the project** | Strongest predictor by every method tested; correlated with its components (notably Oldpeak, r≈0.72) but adds a genuine dose-response signal beyond any single component. |
| `BP_Category` (engineered) | MI, group comparison | MI=0.007 (lowest of all features); disease rate nearly flat across categories (49.5%–62.7%) | **Retain, flagged as low value** | Honest negative finding — RestingBP's weak signal doesn't improve from binning. Kept for interpretability in reporting, not for modelling power. |
| `Oldpeak_Severity` (engineered) | MI vs. source feature | MI=0.088 vs 0.128 for continuous Oldpeak | **Retain alongside (not instead of) `Oldpeak`** | Binning loses information as expected; use continuous `Oldpeak` for modelling, binned version for stakeholder-facing reporting. |
| Week 2's `AgeGroup` / `CholesterolCategory` | Not re-evaluated in Week 3 | Not reconstructed in this notebook (source columns re-derived directly from `Age`/`Cholesterol` in the final dataset instead) | **Not duplicated** | Week 3 avoids repeating Week 2 preprocessing; if these specific bins are needed for Week 4, they can be regenerated from `Age`/`Cholesterol` in the final modelling dataset. |

## Redundancy / Multicollinearity — Summary Decision

No original feature was removed for redundancy. The only meaningful collinearity identified (`HR_Reserve_Pct` with `Age`/`MaxHR`) is retained with a documented modelling constraint rather than deleted, consistent with the instruction not to automatically remove correlated variables.

## Data Leakage — Summary (full detail in notebook Section 9)

The Week 2 imputation of `Cholesterol` used `HeartDisease`-grouped medians for the 172 originally-zero rows. This is a genuine leakage risk affecting ~19% of the dataset and is carried forward as a **documented caveat**, not silently corrected, since resolving it would mean re-doing Week 2's cleaning step outside Week 3's scope. **Recommendation for Week 4:** re-impute those 172 rows with a target-agnostic method, or run a sensitivity check excluding them, before final model training.

No other feature — original or engineered — showed evidence of using post-outcome or target-derived information.
