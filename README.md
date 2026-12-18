# Job_Board_Analysis
# Job Board Application Analysis

## Project Overview

This project analyses student job-board application data across three months (July–September 2026) to identify hiring patterns, understand applicant behaviour, and evaluate employer response performance.

The analysis was conducted to answer three business questions:

1. Which application source generates the highest number of hires per 100 applications, and does its performance vary across role categories?
2. Are applicants who complete all four application steps more likely to be shortlisted?
3. Do paid opportunities receive faster employer responses than unpaid opportunities, and how frequently do applications receive no recorded response?

The dataset is synthetic and contains approximately 1,200 application records.

## Business Objectives

- Evaluate the effectiveness of different application acquisition sources.
- Compare hiring performance across job categories.
- Understand the relationship between application completion and shortlisting.
- Compare employer response times for paid and unpaid opportunities.
- Identify opportunities to improve the applicant experience.

## Dataset Description

Each row represents one job application.

| Column | Description |
|---|---|
| `application_id` | Unique application identifier |
| `applied_on` | Application date |
| `role_category` | Job category |
| `work_mode` | Remote, hybrid, or on-site |
| `stipend_inr_month` | Monthly stipend in INR; 0 indicates unpaid |
| `source` | Application acquisition source |
| `steps_done` | Number of completed application steps (0–4) |
| `shortlisted` | Whether the applicant was shortlisted |
| `interviewed` | Whether the applicant was interviewed |
| `hired` | Whether the applicant was hired |
| `days_to_first_reply` | Days until the first employer response |

## Tools and Technologies

- **Python** – Data analysis
- **Jupyter Notebook** – Development and execution environment
- **Pandas** – Data cleaning, manipulation and aggregation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualisation

## Methodology

### 1. Data Inspection and Cleaning

The initial dataset contained 1,206 records.

The following cleaning operations were performed:

- Removed 6 exact duplicate records.
- Retained 1,200 unique application records.
- Replaced 15 missing application-source values with `unknown`.
- Standardised inconsistent categorical labels, including work-mode formatting.
- Preserved missing reply-time values rather than imputing or deleting them.
- Created additional analytical columns to support comparisons.

### 2. Feature Engineering

The following indicators were created:

- `is_paid`: Identifies whether an application belongs to a paid or unpaid opportunity.
- `no_reply`: Identifies applications without a recorded first response.
- `completed_all_steps`: Identifies applicants who completed all four application steps.
- `hire_flag`: Converts hiring outcomes into numerical indicators.
- `shortlist_flag`: Converts shortlisting outcomes into numerical indicators.

### 3. Exploratory Data Analysis

The analysis used grouping, aggregation, percentage calculations, and comparisons across different application segments.

Key metrics included:

- Hires per 100 applications.
- Shortlisting rate.
- Average and median response time.
- Percentage of applications without a recorded response.

## Key Findings

### Question 1: Application Source Effectiveness

Referral generated the highest overall hiring rate.

| Source | Applications | Hires | Hires per 100 |
|---|---:|---:|---:|
| Referral | 121 | 13 | 10.74 |
| Email | 160 | 13 | 8.12 |
| Search | 439 | 25 | 5.69 |
| College | 208 | 7 | 3.37 |
| Social | 257 | 6 | 2.33 |
| Unknown | 15 | 0 | 0.00 |

Although referral had the highest hiring rate, search generated the highest total number of hires.

Performance also varied across role categories:

| Role Category | Highest-performing Source | Hires per 100 |
|---|---|---:|
| Data | Search | 7.41 |
| Design | Referral | 23.08 |
| Finance | Search | 2.94 |
| Marketing | Referral | 22.22 |
| Operations | College | 20.00 |
| Software | Email | 11.36 |

**Finding:** No single acquisition source consistently performed best across all role categories. Acquisition strategies should therefore consider role-specific performance.

### Question 2: Application Completion and Shortlisting

| Applicant Group | Shortlisting Rate |
|---|---:|
| Completed all four steps | 48.39% |
| Completed fewer than four steps | 9.28% |

**Difference: 39.11 percentage points.**

Applicants who completed all four application steps had a substantially higher observed shortlisting rate.

This indicates a strong association between application completion and shortlisting, although the analysis does not establish causation.

### Question 3: Paid vs Unpaid Response Performance

| Metric | Paid | Unpaid |
|---|---:|---:|
| Total applications | 734 | 466 |
| Applications receiving replies | 638 | 328 |
| Applications without replies | 96 | 138 |
| Average response time | 3.22 days | 7.62 days |
| Median response time | 3 days | 7 days |
| No-reply rate | 13.08% | 29.61% |

**Key observations:**

- Paid applications had a median response time 4 days shorter than unpaid applications.
- Unpaid applications had a 16.53 percentage-point higher no-reply rate.
- The no-reply rate was higher for unpaid applications in July, August and September.

**Finding:** Paid opportunities demonstrated better observed response performance in both response speed and recorded response frequency.

## Visualisation

The project includes a bar chart comparing the percentage of paid and unpaid applications without a recorded employer response.

The visualisation highlights the difference in response performance between the two groups.

## Business Recommendation

Introduce and monitor an employer response-time target, prioritising unpaid opportunities with higher no-reply rates.

Review employer response performance regularly and investigate consistently high no-reply rates. Continue monitoring role-specific acquisition sources before making significant changes to recruitment-channel allocation.

## Data Limitations

- The dataset contains synthetic rather than real-world application data.
- Small sample sizes in certain role-source combinations may produce unstable hiring rates.
- Missing reply times represent applications without a recorded response at the time of the dataset snapshot. They do not necessarily indicate permanent non-response.
- The exact dataset extraction date is unavailable, so recent applications may have had less time to receive replies.
- Differences between paid and unpaid opportunities may also reflect variations in role categories, employers, or applicant characteristics.
- The analysis identifies associations and observed patterns rather than proving causal relationships.

## Project Structure

```text
Job_Board_Analysis/
│
├── README.md
├── Job_Board_Analysis.ipynb
├── job-board-applications.csv
├── job-board-applications-cleaned.csv
└── paid_vs_unpaid_no_reply.png
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Job_Board_Analysis.ipynb`.
5. Ensure the original CSV is available in the notebook's working directory.
6. Run all notebook cells sequentially to reproduce the cleaning, analysis and visualisation.

## Reproducibility

The analysis is implemented in a Jupyter Notebook with documented data-cleaning operations, analytical calculations and visualisation steps.

The original dataset is preserved separately from the cleaned dataset so that the analysis can be reproduced from the initial data.

## AI Assistance Disclosure

ChatGPT was used to assist with understanding analytical methods, structuring parts of the Python workflow, and reviewing the presentation of findings. The code was executed and the analytical outputs were reviewed during the project.

---

**Project:** Student Job Board Application Analysis  
**Analysis Period:** July–September 2026  
**Environment:** Python / Jupyter Notebook
