# Workshop advice — Task 5: Part Lifetime (Survival) Analysis

1. Use **Suvarna as the preferred supplier for both part types** based on this dataset: its Kaplan–Meier median time to failure is longer than Rudrani’s (see `supplier_summary.csv`). This is an observed association, not proof that supplier alone causes the difference.
2. For **Suvarna Pickers**, choose **90 days** from the three tested ages; estimated cost is lowest at that point.
3. For **Suvarna Shuttle boxes**, choose **120 days** from the three tested ages; estimated cost is lowest at that point.
4. Do not apply one age to every part: the two part types have different costs and survival patterns.
5. The cost estimates use the supplied planned-change and failure costs and the Kaplan–Meier survival estimate. They are comparisons of 60, 90 and 120 days, not a proven global optimum.
6. Keep every part that was removed for a planned change or was still running as a censored observation; it had not failed at the recorded end of observation.
7. The data contains nine records with removal dates before fitting dates. These were excluded from the duration analysis and listed in `reversed_date_records.csv`; the source data was not silently altered.
8. The analysis uses 26 December 2026 as the censoring date for the 80 still-running records. Re-run the notebook with a new cut-off date when the dataset is refreshed.
9. A fitter should record the actual fit date, removal date and reason consistently, because incorrect dates or reasons can change the curve and the recommended age.
10. Treat the supplier recommendation as provisional: check incoming quality and collect more observations before making a purchasing decision.

## Tested age cost results

- **Picker / Rudrani:** among 60, 90 and 120 days, 60 days has the lowest estimated cost (₹50.53 per running day).
- **Picker / Suvarna:** among 60, 90 and 120 days, 90 days has the lowest estimated cost (₹31.08 per running day).
- **Shuttle box / Rudrani:** among 60, 90 and 120 days, 90 days has the lowest estimated cost (₹69.43 per running day).
- **Shuttle box / Suvarna:** among 60, 90 and 120 days, 120 days has the lowest estimated cost (₹55.06 per running day).

See `age_cost_comparison.csv` for all 12 estimates and `supplier_survival.png` for the supplier curves.
