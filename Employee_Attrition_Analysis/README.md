# Employee Attrition Analysis

> An exploratory data analysis project investigating employee attrition patterns, workforce composition, and potential retention factors at a manufacturing organisation, using the IBM HR Analytics dataset.

---

## Project Overview

Employee attrition — the rate at which employees leave an organisation — carries real costs in recruitment, lost productivity, and institutional knowledge. This project explores attrition at a simulated company, **ABC Manufacturing Ltd**, on behalf of HR, who want to understand *who* is leaving and *what factors* are associated with that decision before committing resources to predictive machine learning models.

This is an **exploratory data analysis (EDA)** project. It covers business understanding, dataset inspection, data visualisation, and evidence-based business insights. **No predictive model was trained** — the analysis identifies candidate variables for a future modelling phase, but stops short of building or evaluating one.

---

## Business Problem

ABC Manufacturing Ltd's HR department has observed employee turnover and wants to understand it before investing further. Specifically, HR needs clarity on:

- What the current workforce looks like (size, department mix, demographics)
- Which departments and job roles are losing the most staff, proportionally
- Whether age, income, overtime, job satisfaction, and work-life balance are linked to who leaves
- Which variables are worth carrying into a future predictive attrition model

The goal of this phase is to turn those open questions into evidence-based answers HR can act on.

---

## Project Objectives

- Understand the business problem and its impact on the organisation
- Load and inspect the dataset for structure, quality, and completeness
- Perform exploratory data analysis using visualisations and grouped statistics
- Answer seven defined business questions using evidence from the data
- Document workforce observations and possible attrition factors
- Identify candidate variables for future predictive modelling
- Communicate findings clearly for a non-technical HR audience

---

## Dataset

**IBM HR Analytics – Employee Attrition & Performance**
Source: [Kaggle – pavansubhasht/ibm-hr-analytics-attrition-dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

| Property | Value |
|---|---|
| Rows (employees) | 1,470 |
| Columns (variables) | 35 |
| Numerical variables | 26 |
| Categorical variables | 9 |
| Missing values | 0 |
| Duplicate rows | 0 |
| Target variable | `Attrition` (Yes / No) |

Key variables used throughout the analysis include `Department`, `JobRole`, `Age`, `MonthlyIncome`, `OverTime`, `JobSatisfaction`, `WorkLifeBalance`, `EnvironmentSatisfaction`, `StockOptionLevel`, `YearsAtCompany`, `DistanceFromHome`, and `BusinessTravel`.

Three columns — `EmployeeCount`, `StandardHours`, and `Over18` — contain a single constant value across all records and carry no analytical signal; they were excluded from analysis but left unmodified in the source file.

---

## Business Questions

1. What does the company's workforce look like?
2. Which departments have the highest employee attrition?
3. Does age influence attrition?
4. Does monthly income affect retention?
5. Does overtime influence attrition?
6. Which job roles experience the highest turnover?
7. Which variables appear important for future predictive modelling?

---

## Methodology

### Stage 1 — Business Understanding
Defined the business problem, its organisational impact, and the objectives of the analysis before touching the data.

### Stage 2 — Data Loading and Inspection
Loaded the CSV with Pandas and checked dataset dimensions, column data types, missing values, duplicate rows, and descriptive statistics for both numerical and categorical variables.

### Stage 3 — Exploratory Data Analysis
Built and interpreted bar charts, histograms, boxplots, and a pie chart to examine workforce composition and attrition patterns, calculating attrition **rates** (not just raw counts) wherever group sizes differed.

### Stage 4 — Business Question Analysis
Answered each of the seven business questions using grouped statistics and supporting visualisations, consistently distinguishing observed association from causation.

### Stage 5 — Insights and Reflection
Converted statistical findings into plain-language workforce observations and possible attrition factors for an HR audience.

### Stage 6 — Future Modelling (Not Yet Performed)
Shortlisted variables that appear related to attrition as candidate features for a future predictive model. **No machine learning model was trained in this phase.**

---

## Exploratory Data Analysis

### Workforce Composition

![Employee Count by Department](outputs/charts/employee_count_by_department.png)

**Interpretation:** The workforce is concentrated in Research & Development (961 employees, ~65%) and Sales (446 employees, ~30%), with Human Resources a small function (63 employees, ~4%).

### Overall Attrition

![Overall Attrition](outputs/charts/overall_attrition.png)

**Interpretation:** 237 of 1,470 employees (16.1%) have left the company, giving a baseline attrition rate against which all sub-group comparisons are made.

### Attrition by Department

![Attrition by Department](outputs/charts/attrition_by_department.png)

**Interpretation:** Research & Development has the most leavers by raw count (133), simply because it is the largest department.

### Attrition Rate by Department

![Attrition Rate by Department](outputs/charts/attrition_rate_by_department.png)

**Interpretation:** When measured as a rate, Sales has the highest attrition (20.6%), followed by Human Resources (19.1%), while Research & Development has the lowest rate (13.8%) despite having the most departures in absolute terms — showing why rate, not count, is the fairer comparison.

### Attrition Rate by Job Role

![Attrition Rate by Job Role](outputs/charts/attrition_rate_by_job_role.png)

**Interpretation:** Sales Representatives have by far the highest attrition rate (39.8%), followed by Laboratory Technicians (23.9%) and Human Resources staff (23.1%). Research Directors (2.5%) and Managers (4.9%) show the lowest turnover.

### Attrition and Overtime

![Attrition Rate by Overtime](outputs/charts/attrition_rate_by_overtime.png)

**Interpretation:** Employees who work overtime leave at nearly three times the rate of those who don't (30.5% vs 10.4%) — the strongest association observed in this dataset.

### Age Distribution

![Age Distribution](outputs/charts/age_distribution.png)

**Interpretation:** Employee age is roughly centred in the 30s, with a median age of 36 and a range of 18 to 60.

### Age by Attrition

![Age by Attrition](outputs/charts/age_by_attrition.png)

**Interpretation:** Employees who left are younger on average (33.6 years) than those who stayed (37.6 years), and attrition rate declines steadily with age.

### Monthly Income Distribution

![Monthly Income Distribution](outputs/charts/monthly_income_distribution.png)

**Interpretation:** Monthly income is right-skewed — most employees earn in the lower-to-middle range, with a smaller number of high earners pulling the mean above the median.

### Monthly Income by Attrition

![Monthly Income by Attrition](outputs/charts/income_by_attrition.png)

**Interpretation:** Employees who left earn substantially less on average ($4,787) than those who stayed ($6,833), a gap of roughly $2,000 that is even wider at the median.

---

## Key Findings

| Finding | Result | Business Interpretation |
|---|---:|---|
| Overall attrition rate | 16.1% (237 / 1,470) | Baseline turnover level for the organisation |
| Overtime vs no overtime | 30.5% vs 10.4% | Overtime shows the strongest observed association with attrition |
| Highest-attrition department (rate) | Sales — 20.6% | Sales loses staff proportionally faster than other departments |
| Lowest-attrition department (rate) | Research & Development — 13.8% | Despite having the most leavers by count, R&D has the lowest rate |
| Highest-attrition job role | Sales Representative — 39.8% | Entry-level, customer-facing roles are disproportionately affected |
| Age (leavers vs stayers) | 33.6 vs 37.6 years (mean) | Younger employees are more likely to leave |
| Monthly income (leavers vs stayers) | $4,787 vs $6,833 (mean) | Lower-paid employees are more likely to leave |
| Tenure (leavers vs stayers) | 5.1 vs 7.4 years (mean) | Employees tend to leave relatively early in their tenure |

All figures above are calculated directly from `data/HR-Employee-Attrition.csv`.

---

## Business Insights

### Workforce Observations

- The workforce is heavily concentrated in Research & Development (65.4%) and Sales (30.3%), with Human Resources a small function (4.3%).
- 16.1% of the workforce left the company in the period covered by the dataset.
- The workforce is 60% male and 40% female, with married employees the largest marital-status group (45.8%).
- Job levels 1 and 2 together account for 73% of all staff — the organisation is relatively junior-heavy.
- Average tenure is 7.0 years, but employees who left had an average tenure of only 5.1 years.

### Potential Attrition Factors

Each factor below **shows a relationship with** attrition in this dataset — none is presented as a proven cause:

- **OverTime** — attrition rate is 30.5% for overtime workers vs 10.4% for others.
- **MonthlyIncome** — leavers earn roughly $2,000 less on average than stayers.
- **Age** — attrition rate falls steadily from 35.8% (18–25) to 9.2% (36–45).
- **JobRole** — attrition rate ranges from 2.5% (Research Director) to 39.8% (Sales Representative).
- **JobSatisfaction** — lowest-satisfaction employees show a 22.8% attrition rate vs 11.3% for the highest.
- **WorkLifeBalance** — employees reporting poor balance show a 31.3% attrition rate, roughly double the rate for better-balance groups.
- **BusinessTravel** — frequent travellers show a 24.9% attrition rate vs 8.0% for non-travellers.

---

## Potential Predictive Modelling Features

> Predictive modelling was **not performed** in this phase. The variables below were identified as potentially useful candidates for a future employee attrition prediction model, based on the strength of association observed during exploratory analysis.

`OverTime`, `MonthlyIncome`, `Age`, `JobRole`, `Department`, `JobSatisfaction`, `EnvironmentSatisfaction`, `WorkLifeBalance`, `StockOptionLevel`, `YearsAtCompany`, `DistanceFromHome`, `BusinessTravel`

These were shortlisted because they showed a visible difference in attrition rate or distribution between employees who left and those who stayed. A future modelling phase would formally test feature importance rather than relying on visual inspection alone.

---

## Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

Package versions are unpinned in `requirements.txt`; install the listed packages for a working environment.

---

## Project Structure

```text
Employee_Attrition_Analysis/
│
├── data/
│   └── HR-Employee-Attrition.csv
│
├── notebooks/
│   └── Employee_Attrition_Analysis.ipynb
│
├── outputs/
│   └── charts/
│       ├── employee_count_by_department.png
│       ├── attrition_by_department.png
│       ├── attrition_rate_by_department.png
│       ├── attrition_rate_by_job_role.png
│       ├── attrition_rate_by_overtime.png
│       ├── age_distribution.png
│       ├── monthly_income_distribution.png
│       ├── age_by_attrition.png
│       ├── income_by_attrition.png
│       └── overall_attrition.png
│
├── reports/
│   ├── Business_Understanding_Report.docx
│   ├── Dataset_Inspection_Report.docx
│   └── Reflection_Report.docx
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation and Setup

### Clone the repository

```bash
git clone [ADD_GITHUB_REPOSITORY_URL]
cd Employee_Attrition_Analysis
```

### Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate      # macOS / Linux
venv\Scripts\activate         # Windows
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch the notebook

```bash
jupyter notebook notebooks/Employee_Attrition_Analysis.ipynb
```

---

## How to Reproduce the Analysis

1. Clone or download this repository.
2. Install dependencies from `requirements.txt`.
3. Confirm `HR-Employee-Attrition.csv` is present in `data/`.
4. Open `notebooks/Employee_Attrition_Analysis.ipynb` in Jupyter.
5. Run all cells sequentially from top to bottom.
6. Charts will regenerate and save into `outputs/charts/`.
7. Review the business questions, findings, and insights sections at the end of the notebook.

---

## Reports and Documentation

- **`Business_Understanding_Report.docx`** — explains what employee attrition is, its business impact, why HR needs to understand its drivers, and the objectives and business questions guiding this project.
- **`Dataset_Inspection_Report.docx`** — documents dataset dimensions, variable types, missing values, duplicate checks, descriptive statistics, and initial data-quality observations.
- **`Reflection_Report.docx`** — a first-person reflection on what was learned about attrition, EDA, and business-focused data science during this project.

---

## Results

- Overall attrition rate across the workforce is 16.1%.
- Sales shows the highest departmental attrition rate (20.6%); Research & Development the lowest (13.8%), despite having the most leavers in absolute numbers.
- Sales Representative is the highest-turnover job role (39.8%).
- Overtime is the strongest single association found with attrition (30.5% vs 10.4%).
- Employees who left are, on average, younger, lower-paid, and shorter-tenured than those who stayed.
- A shortlist of candidate variables has been identified for a future predictive modelling phase.

---

## Limitations

- This is an **observational dataset** — associations identified do not establish causation.
- No predictive model has been trained or evaluated in this phase; all "predictive features" are candidates only.
- Findings reflect a single organisational dataset and may not generalise to other companies or industries.
- Exploratory analysis alone cannot control for confounding variables (e.g. income, job level, and tenure are likely correlated with each other).
- The dataset represents a snapshot in time and does not capture how attrition risk changes dynamically.

---

## Future Work

### Phase 2 — Predictive Modelling
- Encode categorical variables for modelling
- Prepare and select features based on the candidate list above
- Split data into training and test sets
- Train classification models (e.g. logistic regression, tree-based methods)
- Evaluate using precision, recall, F1-score, and ROC-AUC
- Analyse feature importance and model interpretability

### Phase 3 — Business Dashboard
- Build an interactive HR analytics dashboard (e.g. using Power BI or Streamlit) to let HR explore attrition patterns without opening the notebook

*Both phases are proposed next steps and have not been built as part of this project.*

---

## Conclusion

This exploratory analysis shows that attrition at ABC Manufacturing Ltd is not evenly distributed: it concentrates among younger, lower-paid, overtime-working employees in customer-facing and entry-level roles, particularly within Sales. These evidence-based findings give HR concrete, data-grounded starting points for retention strategy — such as reviewing overtime policy, junior-role compensation, and support for Sales Representatives — even before any predictive model is built. The candidate variables identified here provide a foundation for a future predictive modelling phase.

---

## Internship Context

This project was completed as part of the **AnalystLab Africa Data Science Internship Programme — Week 1: Business Understanding & Data Exploration**.

---

## Author
  
**[Said Abdisalam Ali]**

* **GitHub:** [Said-Abdi](https://github.com/Said-Abdi/AnalystLab-Africa-Data-Science-Internship)
* **LinkedIn:** [Said Abdisalam Ali](https://www.linkedin.com/in/said-abdisalam-260ab637a)