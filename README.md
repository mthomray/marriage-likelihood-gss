# Marriage Likelihood in the United States  
### An Exploratory Analysis Using the General Social Survey (GSS)

## Overview
This project explores how demographic, economic, and cultural characteristics are associated with the likelihood of having ever been married in the United States. Using data from the General Social Survey (GSS), the analysis focuses on population-level patterns rather than individual relationship outcomes.

The project is exploratory in nature and does not make causal claims. All findings are descriptive and intended to highlight broad social patterns related to marriage as a life-course event.

---

## Data Source
The analysis uses data from the **General Social Survey (GSS)**, a nationally representative survey of adults in the United States conducted by NORC at the University of Chicago.

- Dataset: GSS Cumulative File (2000–2022)
- Documentation: https://gss.norc.org/content/dam/gss/get-documentation/pdf/codebook/GSS%202024%20Codebook%20R2.pdf

Raw data and official codebooks are not included in this repo.

---

## Research Questions
The analysis addresses the following questions:

- Who is most likely to have ever been married?
- How does marriage likelihood vary by age, sex, race, education, income, employment status, and religious affiliation?
- To what extent do observed differences reflect life-course timing rather than group characteristics alone?

---

## Methodology
- Reserved GSS codes for non-substantive responses were treated as missing values.
- Categorical variables (sex, race, religion, employment status) were mapped using official GSS definitions.
- Continuous variables such as age, education, and income were grouped into analytically meaningful categories for interpretability.
- Missing data were handled on a variable-by-variable basis rather than through global exclusion.

All analysis is correlational and descriptive.

---

## Key Findings
- **Age** is the strongest factor associated with marriage likelihood, reflecting life-course timing.
- Differences by **sex** are modest.
- Marriage prevalence varies across **racial groups**, reflecting broader structural and demographic patterns.
- **Education and income** are associated with marriage likelihood, though much of this relationship appears tied to delayed marriage among higher-educated and higher-income groups.
- **Employment status** strongly reflects life stage, with students least likely and employed or retired individuals most likely to have ever married.
- **Religious affiliation** is associated with marriage prevalence, with higher rates among religiously affiliated respondents compared to those with no religious affiliation.

---

## Repo Structure
- `notebooks/`
  - `01_data_cleaning.ipynb` – data preparation and variable construction
  - `02_exploratory_analysis.ipynb` – exploratory analysis and visualizations
- `data/processed/`
  - `gss_cleaned.csv` – cleaned, analysis-ready dataset
- `html/`
  - `02_exploratory_analysis.html` – rendered version of the analysis for easy viewing



---

## Limitations
- Results are descriptive and do not establish causality.
- Marriage likelihood is measured as having *ever* been married, not relationship quality or duration.
- Many observed associations are likely influenced by age distribution and life-course timing.

---

## References
NORC at the University of Chicago. (2025). *General Social Survey Codebook and Unweighted Frequencies for the 2024 GSS (Release 2).*  
Data and documentation available at: https://gss.norc.org/content/dam/gss/get-documentation/pdf/codebook/GSS%202024%20Codebook%20R2.pdf
