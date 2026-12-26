# Task 5 submission: Part Lifetime (Survival) Analysis

## Files
- `Task_5_Part_Lifetime_Analysis.ipynb` — reproducible notebook with visible hand-example test, Kaplan–Meier supplier curves, failed-only comparison and cost comparison.
- `cleaned_part_lives.csv` — 701 valid rows, with duration and event/censoring labels.
- `reversed_date_records.csv` — nine records excluded because removal precedes fitting.
- `data_log.md` — cleaning decisions and counts.
- `supplier_survival.png` and `censoring_comparison.png` — generated charts.
- `supplier_summary.csv` and `age_cost_comparison.csv` — numerical results.
- `workshop_advice.md` — 10-sentence workshop recommendation.

## Run
Open the notebook in Google Colab or Jupyter. Upload the CSV files from this folder, or run it from this folder locally. Requirements: Python 3, pandas, numpy and matplotlib. The notebook implements Kaplan–Meier directly and checks the supplied five-part hand example (0.80, 0.53, 0.27). It does not require a paid service.

## Scope note
This completes the certificate-level `START-HERE.md` steps. It does not claim to complete every optional capstone item in the longer README (for example a time-split predictive model, full 2026 policy replay, or a weekly-capacity simulation).
