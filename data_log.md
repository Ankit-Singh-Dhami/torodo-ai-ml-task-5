# Data cleaning log

- Source: `part_lives.csv` supplied in the Task 5 ZIP.
- Original rows: **710**.
- Rows with `removed_on` earlier than `fitted_on`: **9**. These were excluded from the survival analysis and exported, with their original fields, to `reversed_date_records.csv`.
- Valid rows retained: **701**. No valid rows were removed for missing removal dates.
- Missing `removed_on`: **80**; all are marked `still running`. Their duration is measured from `fitted_on` to **2026-12-26**, the analysis cut-off, and they are censored.
- Event definition: `event_observed = 1` only when `reason == failed`. `planned change` and `still running` are censored (`event_observed = 0`).
- Final analysis counts: **573 failures** and **128 censored records**.
- Date parsing used pandas; duration is calendar days between fitting and removal/cut-off. No missing dates or impossible non-positive durations remain in the retained dataset.
- Source columns and values are retained in `cleaned_part_lives.csv`, with added `duration_days`, `event_observed`, and `status` columns.
