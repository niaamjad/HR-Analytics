# HR Analytics: Employee Attrition & Retention Dashboard

An end-to-end data analytics project analyzing employee turnover drivers using the **IBM HR Analytics Dataset** (1,470 employees). This repository combines **Python** for data cleaning, feature engineering, and exploratory data analysis with an interactive, three-page **Power BI** executive dashboard.

![Executive Overview](HR/03_PowerBI_Dashboard/hr-executive-overview.png)
![Compensation](HR/03_PowerBI_Dashboard/hr-compensation.png)
![Satisfaction](HR/03_PowerBI_Dashboard/hr-satisfaction.png)
---

## Project Overview

While the company's baseline attrition rate sits at **16.12% (237 employees)**, high-level averages mask critical retention bottlenecks across specific roles, tenure stages, and compensation tiers. This project uncovers the root causes of employee turnover and translates statistical findings into actionable retention strategies.

### Tech Stack
* **Data Cleaning & Feature Engineering:** Python (`Pandas`, `NumPy`)
* **Exploratory Analysis & Correlation:** Python (`Matplotlib`, `Seaborn`)
* **Business Intelligence & Visualization:** Microsoft Power BI, DAX, Power Query

---

## Key Analytical Findings

* **Role & Overtime Pressure:** **Sales Representatives** experience the highest attrition rate at **39.76%** (more than double the company average). Across all departments, employees working overtime leave at nearly **3x** the rate of those without overtime.
* **Compensation Gap:** Employees who left earned an average monthly income of **$4,787** compared to the company-wide average of **$6,503**. Attrition spikes to **28.61%** among employees earning under **$3,000/month** (`Low (<$3k)`).
* **The First-Two-Year Cliff:** Turnover peaks sharply during the first two years of tenure (~35%–36%) before dropping below 12% after year five.
* **Burnout & Workplace Culture:** In the intersection of **Low Job Satisfaction** and **Bad Work-Life Balance**, attrition surges to **50.00%**. Additionally, employees with frequent business travel leave at **24.91%** compared to **8.00%** for non-traveling staff.

---

## Data Preparation & Feature Engineering (Python)

To ensure statistical accuracy and prevent reporting biases in Power BI, the raw dataset underwent structured preprocessing (`HR_Analytics_Cleaned.csv`):

1. **Redundant Column Removal:** Dropped constant and non-informative columns (`EmployeeCount`, `Over18`, `StandardHours`, `EmployeeNumber`).
2. **Job Level Standardization (`JobLevel_Label`):** Mapped all five organizational tiers (`1: Entry`, `2: Mid`, `3: Senior`, `4: Manager`, `5: Executive`) to prevent missing (`NaN`) values in executive records and preserve hierarchical sorting.
3. **Exact Income Bracketing (`IncomeBracket`):** Applied left-closed intervals (`right=False` in `pd.cut`) across `[0, 3000, 6000, 10000, inf)` so boundary salaries align strictly with their labels (`Low (<$3k)`, `Medium ($3k-$6k)`, `High ($6k-$10k)`, `Very High (≥$10k)`).
4. **Demographic & Satisfaction Grouping:** Engineered readable categorical labels for `AgeGroup`, `JobSatisfaction`, `EnvironmentSatisfaction`, and `WorkLifeBalance`.

---

## Power BI Dashboard Architecture

The Power BI report (`HR_Analytics_Dashboard.pbix`) is designed with a unified visual language—using coral red (`#E63946`) consistently to highlight attrition risk—and features synchronized slicers, a `Reset All Filters` bookmark, and a top-bar **Page Navigator**:

### 1. Executive Overview
* **KPIs:** Total Employees (`1,470`), Attrition Count (`237`), Attrition Rate (`16.12%`), Avg Monthly Income (`$6,503`).
* **Visuals:** Attrition Rate by Job Role (with a `16.1%` company average reference line), Attrition by OverTime, Attrition by Age Group, and Attrition by Department.

### 2. Compensation & Career Progression
* **KPIs:** Avg Monthly Income (`$6,503`), Avg Attrition Income (`$4,787`), Avg Years at Company (`7.01`), Avg Years Since Promotion (`2.19`).
* **Visuals:** Avg Monthly Income by Job Level & Attrition, Attrition Rate by Years at Company (filtered to `≤20` years to eliminate small-sample retirement spikes), Attrition Rate by Income Bracket, and Attrition Rate by Years Since Last Promotion.

### 3. Satisfaction & Culture
* **KPIs:** Attrition Rate (`16.12%`), Avg Job Satisfaction (`2.73 / 4`), Avg Work-Life Balance (`2.76 / 4`), Avg Distance From Home (`9.19 Miles`).
* **Visuals:** Conditional-formatted Heatmap Matrix of Job Satisfaction vs. Work-Life Balance, Attrition Rate by Business Travel, Attrition Rate by Environment Satisfaction, and Avg Years with Current Manager by Attrition.


---

## Actionable Recommendations

1. **Restructure Sales Compensation & Workload:** Audit base-to-commission ratios and overtime distribution for `Sales Representatives` and entry-level staff earning under `$3k/month`.
2. **Strengthen Early-Tenure Onboarding:** Implement structured mentorship and 6-month/12-month career check-ins targeting employees in their first two years.
3. **Manage Travel & Burnout Risk:** Introduce rotational travel policies or compensatory time off for `Travel_Frequently` roles and monitor teams reporting low work-life balance scores.

---

## Repository Structure

```text
├── data/
│   ├── WA_Fn-UseC_-HR-Employee-Attrition.csv   # Raw IBM HR dataset
│   └── HR_Analytics_Cleaned.csv                # Cleaned & feature-engineered dataset
├── notebooks/
│   └── HR_Analytics_EDA.ipynb                  # Python cleaning, feature engineering & EDA
├── dashboard/
│   └── HR_Analytics_Dashboard.pbix             # Interactive 3-page Power BI report
├── images/                                     # Dashboard screenshots for documentation
└── README.md
