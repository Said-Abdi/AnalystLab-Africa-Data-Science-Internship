# Updated Data Dictionary — `final_modelling_dataset.csv`

918 rows × 23 columns. Zero missing values, zero duplicate rows (validated in notebook Section 10).

| Column | Data Type | Description | Original / Engineered | Source | Transformation Applied | Missing Values | Business Meaning | Modelling Role |
|---|---|---|---|---|---|---|---|---|
| `Age` | int64 | Patient age in years | Original | `heart_cleaned.csv` | None | 0 | Patient age | Predictor |
| `Sex` | int64 (0/1) | Patient sex | Original | `heart_cleaned.csv` | Binary-encoded: M=1, F=0 | 0 | Sex-based risk difference | Predictor |
| `RestingBP` | float64 | Resting systolic blood pressure (mm Hg) | Original | `heart_cleaned.csv` | Week 2: 1 disguised-zero value imputed | 0 | Baseline blood pressure | Predictor |
| `Cholesterol` | float64 | Serum cholesterol (mg/dl) | Original | `heart_cleaned.csv` | Week 2: 172 disguised-zero values imputed using **HeartDisease-grouped median** — see leakage caveat below | 0 | Serum cholesterol level | Predictor — **use with caution, see caveat** |
| `FastingBS` | int64 (0/1) | Fasting blood sugar > 120 mg/dl | Original | `heart_cleaned.csv` | None (already binary) | 0 | Diabetic-range fasting glucose flag | Predictor |
| `MaxHR` | int64 | Maximum heart rate achieved during exercise test | Original | `heart_cleaned.csv` | None | 0 | Peak exercise heart rate | Predictor (strong) |
| `ExerciseAngina` | int64 (0/1) | Exercise-induced angina | Original | `heart_cleaned.csv` | Binary-encoded: Y=1, N=0 | 0 | Chest pain during exertion | Predictor (strong) |
| `Oldpeak` | float64 | ST depression induced by exercise relative to rest | Original | `heart_cleaned.csv` | None | 0 | ST-segment depression magnitude | Predictor (strong) |
| `HeartDisease` | int64 (0/1) | Heart disease diagnosis | Original | `heart_cleaned.csv` | None | 0 | Diagnostic outcome | **Target variable** |
| `HR_Reserve_Pct` | float64 | % of age-predicted max HR achieved | **Engineered** | Derived from `Age`, `MaxHR` | `MaxHR / (220 - Age) * 100` | 0 | Age-adjusted exercise capacity | Predictor — do not combine with both `Age` & `MaxHR` in linear models (multicollinearity) |
| `Exercise_Stress_Score` | int64 (0–3) | Composite exercise-stress risk count | **Engineered** | Derived from `ExerciseAngina`, `ST_Slope`, `Oldpeak` | Sum of 3 binary risk conditions | 0 | Count of exercise-stress warning signs | Predictor — **strongest feature in the project** |
| `ChestPainType_ATA` | int64 (0/1) | One-hot: Atypical Angina | Original (encoded) | `heart_cleaned.csv` → `ChestPainType` | One-hot (reference category: ASY) | 0 | Chest pain subtype | Predictor |
| `ChestPainType_NAP` | int64 (0/1) | One-hot: Non-Anginal Pain | Original (encoded) | `heart_cleaned.csv` → `ChestPainType` | One-hot (reference category: ASY) | 0 | Chest pain subtype | Predictor |
| `ChestPainType_TA` | int64 (0/1) | One-hot: Typical Angina | Original (encoded) | `heart_cleaned.csv` → `ChestPainType` | One-hot (reference category: ASY) | 0 | Chest pain subtype | Predictor |
| `RestingECG_Normal` | int64 (0/1) | One-hot: Normal resting ECG | Original (encoded) | `heart_cleaned.csv` → `RestingECG` | One-hot (reference category: LVH) | 0 | ECG reading category | Predictor (weak) |
| `RestingECG_ST` | int64 (0/1) | One-hot: ST-T wave abnormality | Original (encoded) | `heart_cleaned.csv` → `RestingECG` | One-hot (reference category: LVH) | 0 | ECG reading category | Predictor (weak) |
| `ST_Slope_Flat` | int64 (0/1) | One-hot: Flat ST slope | Original (encoded) | `heart_cleaned.csv` → `ST_Slope` | One-hot (reference category: Down) | 0 | Peak exercise ST slope | Predictor (strong) |
| `ST_Slope_Up` | int64 (0/1) | One-hot: Upsloping ST slope | Original (encoded) | `heart_cleaned.csv` → `ST_Slope` | One-hot (reference category: Down) | 0 | Peak exercise ST slope | Predictor (strong) |
| `BP_Category_Hypertension_Stage1` | int64 (0/1) | One-hot: RestingBP 130–139 | **Engineered** (encoded) | Derived from `RestingBP` | Clinical binning + one-hot (reference category: Elevated) | 0 | Blood pressure risk tier | Predictor (weak — reporting/interpretability use) |
| `BP_Category_Hypertension_Stage2` | int64 (0/1) | One-hot: RestingBP ≥ 140 | **Engineered** (encoded) | Derived from `RestingBP` | Clinical binning + one-hot | 0 | Blood pressure risk tier | Predictor (weak) |
| `BP_Category_Normal` | int64 (0/1) | One-hot: RestingBP < 120 | **Engineered** (encoded) | Derived from `RestingBP` | Clinical binning + one-hot | 0 | Blood pressure risk tier | Predictor (weak) |
| `Oldpeak_Severity_Moderate_Severe` | int64 (0/1) | One-hot: Oldpeak > 1 | **Engineered** (encoded) | Derived from `Oldpeak` | Clinical binning + one-hot (reference category: Mild) | 0 | ST-depression severity band | Predictor (moderate — reporting use; prefer continuous `Oldpeak` for modelling) |
| `Oldpeak_Severity_None` | int64 (0/1) | One-hot: Oldpeak ≤ 0 | **Engineered** (encoded) | Derived from `Oldpeak` | Clinical binning + one-hot | 0 | ST-depression severity band | Predictor (moderate) |

## Known Data Quality Caveat

**`Cholesterol`** was imputed in Week 2 using the median value **grouped by the target variable (`HeartDisease`)** for the 172 rows (18.7% of the dataset) that originally had implausible zero readings. This introduces a documented target-leakage risk. See `Feature_Evaluation_and_Selection_Summary.md` and notebook Section 9 for full detail and Week 4 recommendations before this column is used for final model training.
