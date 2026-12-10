# Healthcare Data Preprocessing & BI Dashboard

A personal portfolio project covering the first steps of a data analytics pipeline: cleaning and securing a hospital admissions dataset in Python, then building a Business Intelligence dashboard in Looker Studio.

## Context

This project was built solo to practice end-to-end data work, from raw data to decision-ready visualizations. The preprocessing notebook prepares the data, and the cleaned output feeds a Looker Studio dashboard.

**Dashboard:** [View the Looker Studio report](https://datastudio.google.com/embed/reporting/497c650f-068b-41ca-8cc2-ed03d29cf81e/page/p_crgma7t08d)

## Dataset

The raw file, `healthcare_dataset.csv`, contains **55,500 hospital admission records** across **15 variables**:

- **Demographics:** age, gender, blood type
- **Clinical:** medical condition, medication, test results, admission type
- **Administrative:** doctor, hospital, insurance provider, room number, billing amount
- **Dates:** admission and discharge dates

## Data Quality Issues Addressed

| Issue | Treatment |
|---|---|
| Dates stored as text | Converted to `datetime` |
| 534 exact duplicate rows | Removed (first occurrence kept) |
| 106 negative billing amounts (0.19%) | Removed as logically invalid |
| Inconsistent name casing (e.g. "LesLie TErRy") | Normalized (whitespace, title case) |
| Directly identifying patient names | Replaced by random unique IDs (`PAT#####`) |

## Pipeline

1. **Initial inspection:** structure, data types, missing values and descriptive statistics.
2. **Temporal conversion:** date columns cast to `datetime`.
3. **Deduplication:** exact duplicates dropped.
4. **Outlier treatment:** negative billing amounts filtered out.
5. **Normalization and pseudonymization:** names cleaned, mapped to unique random patient IDs, then dropped.
6. **Export:** cleaned dataset saved as `healthcare_clean.csv`.

## Result

A clean dataset of **54,860 rows**: duplicate-free, consistent on billing amounts, and pseudonymized, ready to be used as the data source for the BI dashboard.

## Tech Stack

- Python (pandas, NumPy)
- Google Colab
- Looker Studio

## Files

- `Healthcare_pretreatment.ipynb`: preprocessing notebook
- `Healthcare_dataset.csv`: raw dataset
- `healthcare_clean.csv`: cleaned dataset used in the dashboard

## Sources:
- `Healthcare dataset` on Kaggle ([Link](https://www.kaggle.com/datasets/prasad22/healthcare-dataset))