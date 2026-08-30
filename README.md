# HealthConnect Clinic — Week 4: Machine Learning Problem Definition & Initial Data Assessment

## AnalystLab Africa Experience Lab Internship Programme

**Internship Track:** Data Science
**Project Stage:** Week 4 — Project Kickoff & Problem Understanding

---

## 📌 Project Overview

HealthConnect Clinic is a **fictional healthcare provider** created for the **AnalystLab Africa Experience Lab Internship Programme**.

The clinic manages appointment-based outpatient services and is exploring how **data science, machine learning, and generative AI** can support better operational decision-making and improve the patient support experience.

### Project Title

**Improving Patient Appointment Attendance and Healthcare Support Using Data and AI**

---

## 🎯 Business Problem

HealthConnect Clinic is experiencing several operational and patient-support challenges:

* Patients missing scheduled appointments.
* Difficulty identifying factors associated with appointment no-shows.
* Inefficient utilisation of appointment slots when patients fail to attend.
* Repetitive patient enquiries regarding appointments and clinic procedures.
* A need to improve patient engagement and administrative support.

These challenges create an opportunity to use data-driven methods to better understand appointment attendance patterns and support more efficient clinic operations.

---

## ❓ Central Project Question

> **How can HealthConnect Clinic use data and AI to reduce missed appointments and improve the patient support experience?**

---

## 🧑‍💻 Internship Track

This repository contains the **Data Science track contribution** to the shared HealthConnect Experience Lab project.

Other internship tracks contribute complementary work to the overall project:

* Project Management
* Data Analytics
* Data Science
* Machine Learning Engineering
* Generative AI

The Data Science contribution focuses specifically on **machine learning problem definition, initial data assessment, target definition, feature assessment, and preparation for future predictive modelling**.

---

# 📅 Week 4 Objective

According to the AnalystLab Africa Week 4 assignment, this stage focuses on:

* Problem understanding
* Resource review
* Initial data assessment
* Machine learning problem definition
* Initial modelling planning

The Data Science track objectives were to:

1. Review the appointment dataset and data dictionary.
2. Assess the quality and suitability of the data for a no-show prediction task.
3. Define the machine learning problem.
4. Define the target variable and candidate features.
5. Determine how appointment cancellations should be handled.
6. Propose an initial modelling approach.
7. Identify important modelling considerations.
8. Document assumptions, limitations, risks, and dependencies.

> **Important:** No machine learning model has been trained, validated, or deployed at this stage.

Week 4 is therefore a **problem-definition and initial assessment stage**, rather than a final machine learning implementation stage.

---

# 📂 Resources Used

| File                                                | Description                                                                            |
| --------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `data/raw/HealthConnect_Appointment_Data.csv`       | 5,000 fictional and anonymised appointment records.                                    |
| `data/raw/HealthConnect_Data_Dictionary.csv`        | Variable definitions for the appointment dataset.                                      |
| `data/raw/HealthConnect_Clinic_Knowledge_Base.docx` | Approved fictional clinic information used for cross-context validation and awareness. |

All original resources are stored in:

```text
data/raw/
```

The original files were kept **unmodified**.

No transformed or processed dataset was produced during Week 4 because this stage focused primarily on **problem definition, assessment, and planning**.

---

# 🗂️ Project Structure

```text
HealthConnect_Week4/
│
├── README.md
│
├── data/
│   ├── raw/
│   │   ├── HealthConnect_Appointment_Data.csv
│   │   ├── HealthConnect_Data_Dictionary.csv
│   │   └── HealthConnect_Clinic_Knowledge_Base.docx
│   │
│   └── processed/
│       └── # Reserved for future cleaned/derived datasets
│
├── notebooks/
│   └── HealthConnect_Week4_Analysis.ipynb
│
├── documentation/
│   ├── Track_Specific_Document_ML_Problem_Definition.pdf
│   └── Week_4_Project_Summary.pdf
│
├── reports/
│   └── figures/
│       └── # Exported charts and visualisations
│
├── requirements.txt
│
└── .gitignore
```

---

# 🔬 Methodology

The Week 4 assessment followed a structured data-science workflow.

## 1. Data Loading and Inspection

The appointment dataset and supporting resources were loaded and inspected using Python.

Initial inspection focused on:

* Dataset dimensions
* Column names
* Data types
* Unique values
* Patient identifiers
* Appointment identifiers
* Target variable structure

---

## 2. Data Quality Assessment

The dataset was assessed for potential quality problems, including:

* Missing values
* Duplicate records
* Duplicate appointment IDs
* Logical inconsistencies
* Reminder logic
* No-show counts
* Booking lead-time calculations
* Weekday labelling
* Appointment timing
* Cross-checks against the clinic Knowledge Base

---

## 3. Target Variable Assessment

The primary outcome variable examined was:

```text
appointment_outcome
```

The observed outcome categories were:

* No-Show
* Attended
* Cancelled

The distribution was examined to understand whether the data could support a future binary no-show prediction task.

---

## 4. Candidate Feature Assessment

Potential predictor variables were reviewed based on:

* Availability before the appointment
* Relevance to appointment attendance
* Data quality
* Potential leakage
* Operational usefulness
* Future model interpretability

No predictive model was trained during this stage.

---

## 5. Machine Learning Problem Definition

The proposed future machine learning task is a **binary classification problem**.

The proposed target is:

```text
is_no_show
```

Where:

```text
1 = No-Show
0 = Attended
```

Cancelled appointments require separate consideration because cancellation occurs before or instead of the appointment attendance outcome.

The final treatment of cancellations should therefore be confirmed before model development.

---

# 📊 Initial Data Assessment

The appointment dataset contains:

| Metric                    |          Result |
| ------------------------- | --------------: |
| Total records             |           5,000 |
| Total columns             |              18 |
| Unique patients           |           1,696 |
| Duplicate rows            | None identified |
| Duplicate appointment IDs | None identified |

Overall, the dataset was found to be **structurally clean** based on the checks performed.

---

# 🎯 Appointment Outcome Distribution

The target field contains three appointment outcomes:

| Appointment Outcome | Approximate Share |
| ------------------- | ----------------: |
| No-Show             |             48.5% |
| Attended            |             46.3% |
| Cancelled           |              5.3% |

The relatively high proportion of no-show appointments makes appointment attendance a potentially meaningful prediction problem for further investigation.

However, the target definition and treatment of cancelled appointments must be finalised before model training.

---

# ⚠️ Key Data Quality Observations

Two important issues were identified during the initial assessment.

## 1. `waiting_time_minutes` — Potential Leakage Concern

The variable:

```text
waiting_time_minutes
```

is populated for the large majority of No-Show appointments.

This raises a potential **data leakage concern**.

Before including this variable in a predictive model, the project team must establish:

* When the value is recorded.
* Whether it is available before the appointment.
* Whether it depends on information generated after the attendance outcome.
* Whether the feature would realistically be available at prediction time.

If the variable is only known after or around the appointment outcome, using it for prediction would not be appropriate.

---

## 2. Sunday Appointment Inconsistency

The dataset contains Sunday appointments.

However, the HealthConnect Clinic Knowledge Base states that the clinic is closed on Sundays.

This creates a cross-source consistency issue that requires clarification.

Possible explanations could include:

* Data-entry errors.
* Incorrect scheduling records.
* Exceptions to normal clinic operations.
* Synthetic-data generation inconsistencies.

The issue should be resolved before relying on appointment-day features in future modelling.

---

# 🧠 Proposed Machine Learning Problem

The proposed machine learning problem is:

> **Predict whether a scheduled appointment will result in a no-show, using information that is available before the appointment takes place.**

### Problem Type

**Supervised Learning → Binary Classification**

### Proposed Target

```text
is_no_show
```

### Target Definition

```text
1 → Patient does not attend the scheduled appointment
0 → Patient attends the scheduled appointment
```

Cancelled appointments should not automatically be treated as either attended or no-show without an agreed business definition.

---

# 🧩 Candidate Features

Potential features for future modelling should be selected based on whether they are:

* Available before the appointment.
* Relevant to attendance behaviour.
* Operationally meaningful.
* Free from target leakage.
* Consistently recorded.

Candidate feature categories may include:

* Appointment timing
* Booking lead time
* Patient history
* Reminder information
* Appointment characteristics
* Scheduling information
* Historical attendance behaviour
* Other variables approved by the project team

Final feature selection should occur after the unresolved data-quality questions have been addressed.

---

# 🚫 Data Leakage Considerations

A major modelling consideration is ensuring that every predictor would realistically be available **at the time the prediction is made**.

Variables generated after the appointment or after the outcome becomes known should not be used as predictors.

Particular attention should therefore be given to:

```text
waiting_time_minutes
```

The feature should remain under review until its measurement timing and operational meaning are confirmed.

---

# 🔄 Cancellation Handling

The dataset contains three outcomes:

```text
No-Show
Attended
Cancelled
```

For the proposed binary classification problem, cancellation treatment must be explicitly defined.

Possible approaches include:

### Option 1 — Exclude cancellations

Train the model using:

```text
No-Show
Attended
```

This creates a clean binary attendance problem.

### Option 2 — Treat cancellations as a separate outcome

Use a future multi-class classification framework:

```text
Attended
No-Show
Cancelled
```

### Recommended Week 4 Direction

For the initial no-show prediction objective, **exclude cancelled appointments from the binary modelling dataset**, provided the project team confirms that this reflects the intended business question.

This decision should be documented and reviewed before model training.

---

# 📈 Exploratory Analysis

Exploratory analysis was conducted to understand relationships between candidate predictors and appointment outcomes.

The analysis remained **descriptive** at this stage.

No formal predictive modelling was performed.

No statistical significance testing was used to claim causal relationships.

The notebook contains the supporting exploratory analysis and visualisations.

---

# 📊 Visualisations

Charts generated during the analysis are stored under:

``
### Appointment Outcome Distribution

This horizontal bar chart illustrates the baseline breakdown of all 5,000 scheduled appointments in the dataset. It shows that **No-Show** (2,423) and **Attended** (2,314) represent the primary outcomes, while **Cancelled** appointments make up a smaller fraction (263).

![Appointment Outcome Distribution](reports/figures/outcome_distribution.png)

### No-Show Rate by Distance Band

This vertical bar chart evaluates how proximity to the clinic impacts attendance. While no-show rates remain relatively consistent (~46–49%) for patients living within 20 km of the clinic, the rate jumps significantly to nearly 58% for patients residing more than 20 km away.

![No-Show Rate by Distance Band](reports/figures/noshow_by_distance.png)
``

The visualisations support understanding of:

* Appointment outcome distribution
* Candidate feature distributions
* Appointment timing patterns
* No-show patterns
* Other relevant descriptive relationships

---

# 🔎 Key Findings

The initial assessment produced the following major findings:

### Finding 1 — Structurally Clean Dataset

The dataset contains:

* 5,000 appointment records
* 18 columns
* 1,696 unique patients

No duplicate rows or duplicate appointment IDs were identified during the assessment.

---

### Finding 2 — High No-Show Proportion

No-show appointments represent approximately:

```text
48.5%
```

of the recorded appointment outcomes.

This indicates that missed appointments are a substantial component of the synthetic dataset.

---

### Finding 3 — Potential Leakage

`waiting_time_minutes` requires further investigation because its availability appears closely associated with the No-Show outcome.

This feature should not be included in a future model until its timing and meaning are confirmed.

---

### Finding 4 — Sunday Scheduling Inconsistency

Sunday appointments exist in the dataset despite the Knowledge Base indicating that the clinic is closed on Sundays.

This issue should be resolved before relying on weekday or scheduling-day information.

---

# 📝 Assumptions

The Week 4 analysis uses the following assumptions:

1. The HealthConnect Clinic dataset is fictional and synthetic.
2. The dataset is assumed to represent a plausible appointment-management environment.
3. `appointment_outcome` is assumed to be recorded consistently.
4. The proposed prediction would support clinic staff rather than replace human decision-making.
5. Any future model should only use information available at the time of prediction.
6. Final target and feature definitions require project-team confirmation.

---

# ⚠️ Limitations

This assessment has several limitations:

* The dataset is fictional and synthetic.
* Findings cannot be generalised to real-world healthcare populations.
* The measurement timing of `waiting_time_minutes` remains unresolved.
* The Sunday appointment inconsistency has not yet been reconciled.
* No predictive model has been trained.
* No model performance has been measured.
* No statistical significance testing has been performed.
* Exploratory relationships are descriptive and should not be interpreted as causal.
* The dataset may not represent the complexity of real clinical appointment behaviour.

---

# 🛡️ Risks and Dependencies

Important risks and dependencies include:

## Data Risks

* Potential data leakage.
* Inconsistent source information.
* Unresolved feature definitions.
* Synthetic-data limitations.

## Modelling Risks

* Class imbalance or future distribution shift.
* Overfitting.
* Data leakage.
* Limited generalisability.
* Performance limitations caused by available features.

## Project Dependencies

Future modelling depends on:

* Confirmation of the target definition.
* Agreement on cancellation treatment.
* Resolution of `waiting_time_minutes`.
* Resolution of Sunday appointment inconsistencies.
* Agreement on the final feature set.
* Team approval of the modelling approach.

## Ethical Considerations

A no-show prediction system should be used responsibly.

Predictions should support operational planning and patient engagement rather than unfairly penalising patients.

Any future implementation should consider:

* Fairness
* Transparency
* Privacy
* Human oversight
* Appropriate use of predictions
* Avoiding discriminatory decision-making

---

# 🚀 Proposed Future Modelling Workflow

Once the Week 4 questions are resolved, the following workflow is proposed:

```text
Raw Data
   ↓
Data Validation
   ↓
Target Definition
   ↓
Cancellation Handling
   ↓
Data Cleaning
   ↓
Feature Engineering
   ↓
Feature Selection
   ↓
Train / Validation / Test Split
   ↓
Baseline Model
   ↓
Model Training
   ↓
Model Evaluation
   ↓
Error Analysis
   ↓
Model Comparison
   ↓
Interpretability
   ↓
Final Model Selection
   ↓
Deployment Planning
```

Because multiple appointments may belong to the same patient, the future train/validation/test strategy should also consider **patient-level grouping** to reduce the risk of information leakage across datasets.

---

# 📅 Week 5 Focus

The next project stage is expected to focus on:

1. Confirming the target variable.
2. Finalising the feature set.
3. Resolving `waiting_time_minutes`.
4. Resolving the Sunday appointment inconsistency.
5. Formal feature engineering.
6. Data preprocessing.
7. Encoding categorical variables where appropriate.
8. Handling missing values.
9. Performing a patient-grouped train/validation/test split.
10. Establishing a baseline classifier.
11. Evaluating the baseline using appropriate classification metrics.

---

# 🛠️ Tools and Technologies

The Week 4 analysis was conducted using:

* **Python 3**
* **pandas**
* **NumPy**
* **Matplotlib**
* **Jupyter Notebook**
* **nbconvert**

These tools were used for data loading, inspection, quality assessment, exploratory analysis, and documentation.

---

# ⚙️ Installation and Setup

## 1. Clone the Repository

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd HealthConnect_Week4
```

Replace `<YOUR-GITHUB-REPOSITORY-URL>` with the actual GitHub repository URL.

---

## 2. Create a Virtual Environment

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook notebooks/HealthConnect_Week4_Analysis.ipynb
```

Alternatively, execute the notebook from the command line:

```bash
jupyter nbconvert \
    --to notebook \
    --execute \
    --inplace \
    notebooks/HealthConnect_Week4_Analysis.ipynb
```

The notebook reads the original resources directly from:

```text
data/raw/
```

No additional data preparation is required for reproducing the Week 4 assessment.

---

# 📄 Documentation

The repository contains two main documentation deliverables.

### Main Technical Deliverable

```text
documentation/Track_Specific_Document_ML_Problem_Definition.pdf
```

This document contains the detailed Data Science track analysis, including:

* Machine learning problem definition
* Data assessment
* Target definition
* Feature considerations
* Cancellation handling
* Modelling considerations
* Risks
* Dependencies
* Recommendations

### Week 4 Summary

```text
documentation/Week_4_Project_Summary.pdf
```

This document provides a concise project summary and outlines the planned Week 5 activities.

---

# 📓 Notebook

The primary analytical notebook is:

```text
notebooks/HealthConnect_Week4_Analysis.ipynb
```

It contains the supporting:

* Data inspection
* Data-quality checks
* Exploratory analysis
* Target distribution analysis
* Descriptive findings
* Visualisations
* Initial modelling considerations

---

# 📌 Important Project Status

| Project Component               | Week 4 Status |
| ------------------------------- | ------------- |
| Dataset reviewed                | ✅ Completed   |
| Data dictionary reviewed        | ✅ Completed   |
| Initial data-quality assessment | ✅ Completed   |
| Target explored                 | ✅ Completed   |
| Candidate features reviewed     | ✅ Completed   |
| ML problem defined              | ✅ Completed   |
| Cancellation approach proposed  | ✅ Completed   |
| Risks documented                | ✅ Completed   |
| Limitations documented          | ✅ Completed   |
| Model training                  | ⏳ Not started |
| Model validation                | ⏳ Not started |
| Model deployment                | ⏳ Not started |

---

# 🔮 Future Improvements

Future project stages may extend the solution through:

* More robust feature engineering.
* Historical patient attendance features.
* Improved reminder-related features.
* Multiple machine learning algorithms.
* Hyperparameter optimisation.
* Cross-validation.
* Model explainability.
* Fairness assessment.
* Monitoring for data drift.
* Model performance monitoring.
* Integration with clinic appointment workflows.
* Generative AI support for patient enquiries.
* Human-in-the-loop decision support.

---

# 🏥 Expected Business Value

If successfully developed and validated in future stages, a no-show prediction solution could help the fictional HealthConnect Clinic to:

* Identify appointments with a higher likelihood of non-attendance.
* Improve appointment-slot planning.
* Support more targeted patient engagement.
* Reduce avoidable unused appointment capacity.
* Improve administrative efficiency.
* Provide data-driven operational insights.

The predictive system should be treated as a **decision-support tool**, not an autonomous decision-maker.

---

# 🔐 Data Privacy and Responsible Use

All project data is fictional and synthetic.

No real patient information is used.

If a similar system were ever developed using real healthcare data, appropriate safeguards would be required, including:

* Data privacy controls
* Access management
* Secure storage
* Data minimisation
* Appropriate governance
* Ethical review
* Human oversight
* Responsible model deployment

---

# ⚠️ Fictional and Synthetic Data Disclaimer

**HealthConnect Clinic, its patients, appointment records, and associated resources are entirely fictional and synthetic.**

The project was created specifically for the **AnalystLab Africa Experience Lab Internship Programme**.

No real patient, clinic, or healthcare data is used in this repository.

Therefore:

> **All statistics, observations, findings, and conclusions in this repository apply only to the synthetic HealthConnect dataset and must not be interpreted as claims about real-world healthcare operations, patients, or clinical behaviour.**

---

# 📚 References and Supporting Materials

The following project resources support the Week 4 analysis:

```text
data/raw/HealthConnect_Appointment_Data.csv
data/raw/HealthConnect_Data_Dictionary.csv
data/raw/HealthConnect_Clinic_Knowledge_Base.docx
documentation/Track_Specific_Document_ML_Problem_Definition.pdf
documentation/Week_4_Project_Summary.pdf
notebooks/HealthConnect_Week4_Analysis.ipynb
```

---

# 👤 Author

**SAID ABDISALAM**

**Internship Track:** Data Science
**Programme:** AnalystLab Africa Experience Lab Internship Programme

---

# 🙏 Acknowledgements

Special appreciation to **AnalystLab Africa** for providing the Experience Lab internship environment and the opportunity to apply data-science concepts to a structured project scenario.

This Week 4 contribution provided practical experience in:

* Machine learning problem definition
* Initial data assessment
* Data-quality evaluation
* Target-variable definition
* Feature assessment
* Data leakage awareness
* Responsible AI considerations
* Machine learning project planning

---

## ⭐ Project Status

**Current Stage:** Week 4 — Project Kickoff & Problem Understanding

**Status:** Completed

**Next Stage:** Week 5 — Feature Engineering, Preprocessing & Baseline Modelling

---

> **HealthConnect Clinic — Using Data and AI to Support Better Healthcare Decisions**
