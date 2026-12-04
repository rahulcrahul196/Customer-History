Prepare Customer History

1. Project Overview

This project prepares a synthetic customer churn dataset for further analysis.

2. Input and Output

- Input file: "practice-data.csv"
- Data dictionary: "data-dictionary.csv"
- Cleaned output: "customer_history_cleaned.csv"
- Validation file: "validation-template.csv"

The original input file is preserved.

3. Tools Used

- Python
- Pandas
- Scikit-learn
- JupyterLab

4. Data Preparation

- Inspected missing values.
- Checked duplicate rows.
- Preserved "customer_id" as text.
- Encoded contract categories into numerical values.
- Saved the cleaned dataset with 160 rows and 6 columns.

5. Validation

Three validation cases were performed:

- T01: Normal input
- T02: Missing or empty input
- T03: Constraint violation

Screenshots and observed results are recorded in "validation-template.csv".

6. Split Plan

- Training data: 80% (128 rows)
- Testing data: 20% (32 rows)
- Random state: 42

7. Assumptions and Limitations

- The supplied data is synthetic practice data.
- No missing values were detected.
- Customer IDs repeat in the dataset; their meaning has not been confirmed.
- A random row split may place records with the same customer ID in both sets.
- Contract encoding uses numerical category labels; the numbers do not represent an actual ranking.
- No predictive model was trained.