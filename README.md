# Workora Data Analytics — Task 1
## Data Cleaning & Structural Validation

This project analyses synthetic customer records for the fictional Zephyrlink Fibre broadband company. The Python/Pandas cleaning workflow is reproducible and includes an audit trail, structural validation and a detailed cleaning report.

## Files

- [Cleaned dataset](zephyrlink_customers_clean.csv)
- [Executed Jupyter notebook](Workora_Task_1_Cleaning.ipynb)
- [Cleaning log and report (PDF)](Workora_Task_1_Cleaning_Log.pdf)
- [Original synthetic dataset](zephyrlink_customers_raw.csv)

## Results

| Measure | Result |
| --- | ---: |
| Raw records | 4,038 |
| Exact duplicate rows removed | 30 |
| Conflicting duplicate customer rows removed | 8 |
| Unique cleaned customers | 4,000 |
| Final validation checks passed | 18/18 |

The workflow standardises categorical values and date formats, repairs validly inferable values, flags uncertain corrections, checks numerical ranges and verifies the output against the original data.

## Reproduce

1. Download the repository and open the notebook in Jupyter or Google Colab.
2. Keep the raw CSV in the notebook's working directory.
3. Install pandas and numpy if needed.
4. Run all cells in sequence to reproduce the clean CSV.

The original file is preserved. Unknown values are kept blank rather than invented. The monthly charge imputation rule matched 99.67% of known charges; two uncertain monthly charges remain blank. All data are synthetic practice material.
