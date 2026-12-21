## Project Overview
The **Healthcare Network Analytics** project is an end-to-end data analysis and business intelligence solution built with **Python** (`pandas`, `numpy`, `matplotlib`) and **Power BI**. Using five years of hospital admission records (`healthcare_dataset.csv`, May 2019 – May 2024), the project cleans and transforms raw patient data, performs exploratory data analysis (EDA), and delivers an interactive dashboard for monitoring medical condition volumes, treatment costs, insurance coverage, emergency admission trends, and high-priority clinical cases.

### Data Cleaning & Feature Engineering
- **Initial Dataset:** 55,500 rows × 15 columns (no missing values).
- **Deduplication:** Removed 534 exact duplicate records, leaving **54,966 unique admissions**.
- **Text Standardization:** Trimmed whitespace and converted inconsistent patient `Name` casing to Title Case.
- **Billing Remediation:** Replaced negative `Billing Amount` entries (minimum was `-2,008.49`) with the column mean, adjusting the minimum to `$9.24` and the mean to `$25,594.54`.
- **Feature Engineering:** Converted date columns to `datetime` to derive `Length_of_stay` (in days) and `Admission_month` (`YYYY-MM`), resulting in a **54,966 × 16** analysis-ready dataset exported to Excel (`cleaned_healthcare_dataset.xlsx`).

---

## Key Findings
- **Medical Condition Distribution:** Patient volume is remarkably balanced across all six conditions, ranging from **9,095 (Asthma)** to **9,218 (Arthritis)**—a spread of just 123 patients. Diabetes follows closely at **9,216**, with Hypertension (**9,151**), Obesity (**9,146**), and Cancer (**9,140**) in between.
- **Patient Age Profile:** Admissions span ages **13 to 89**, with an average age of **51.54 years** (median: **52**), evenly distributed across adult age brackets.
- **Treatment Cost Trends:** Over the 61-month period (May 2019 – May 2024), the overall average billing amount is **$25,594.54**. Monthly averages remain stable between **~$24,900 and ~$26,300** with no strong upward or downward trend.
- **Age vs. Treatment Cost:** There is no strong linear relationship between patient age and billing amount. Senior patients (**Age 60+**) average **$25,563.59**, virtually identical to the overall network average (**$25,594.54**).
- **Insurance Market Share:** Coverage is nearly evenly split across all five providers (~20% each): **Cigna (11,139)**, **Medicare (11,039)**, **UnitedHealthcare (11,014)**, **Blue Cross (10,952)**, and **Aetna (10,822)**.
- **Emergency Admission Seasonality:** Emergency admissions stay steady year-round (**1,452–1,573 per month**), peaking in **July (1,573)** and dipping in **February (1,452)**.
- **High-Cost Tier (Top 10%):** **5,497 admissions** exceed the 90th percentile of `Billing Amount`, representing the primary group for financial review.
- **Priority Cases:** **6,038 admissions (~11.0% of cleaned records)** are both **Emergency** admissions and returned **Abnormal** test results, flagging the highest-priority clinical cohort.
```[cite: 1]
