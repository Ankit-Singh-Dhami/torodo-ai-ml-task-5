# Task 5: Part Lifetime (Survival) Analysis

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full project. It is optional.

Torodo Internship · AI & Machine Learning · Task 5 · Level: Capstone · about 30 hours

## The situation

When a picker breaks on a running loom at Tantuvi Textiles (fictional), the cloth under it is ruined. Changing a part early wastes a good part. The workshop manager wants to know the right age to change each part.

You have 710 part histories. Many of them have no ending: the part is still running, or a fitter took it out before it failed. Most first attempts at this problem throw those rows away, and get a wrong answer that looks right.

Build a model that uses every row properly, turn it into a change rule with a cost, and prove that it beats what the workshop does now.

## What's in the kit

| File | What it is |
| --- | --- |
| `part_lives.csv` | Every picker and shuttle box fitted on 40 looms since January 2023. 710 rows: `part_id`, `loom`, `hall`, `part`, `supplier`, `loom_speed`, `humidity`, `vibration_day_10`, `fitted_on`, `removed_on`, `reason`. |
| `costs.csv` | What a planned change and a failure during weaving cost, including lost cloth. 2 rows: `part`, `planned_change_inr`, `failure_inr`. |
| `unfinished_lives.md` | A two-page explanation of censored records, Kaplan-Meier by hand and the cost formula. **Read this first.** |
| `workshop_rules.md` | How parts are changed today, the weekly limit and what the workshop will accept. |
| `internship_report_guide.md` | How to write the internship report and slides your college will ask for, with a section-by-section outline. |

## Steps

1. Read unfinished_lives.md and work the five-part example by hand. Then change one number and work it again.
2. Clean part_lives.csv: dates in the wrong order, impossible ages and gaps. Write a data log, and mark every record as finished (failed) or unfinished.
3. Write your own Kaplan-Meier function, test it on the hand example, and compare it with a library such as lifelines or scikit-survival.
4. Plot survival curves for each part and supplier with their ranges. Show beside them the wrong curve you get if unfinished records are dropped.
5. Fit a model with supplier, loom speed, humidity and the early vibration reading (Cox, Weibull, or a survival forest). Check its main assumption.
6. Split by time, not at random: train on parts fitted before 1 January 2026 and test on parts fitted after. For training, pretend that today is 31 December 2025: a part that was still running on that day is an unfinished life, even if the file shows how it ended in 2026. Otherwise your model already knows the future. Report how well the model ranks parts and how well its predicted survival matches what happened.
7. Say which factors matter, by how much and how sure you are. Test if the day-10 vibration reading is worth collecting.
8. Work out the cost for each day at every change age for each part and supplier. Find the best age and show how flat the curve is around it.
9. Replay 2026 with three policies: what really happened, one simple age rule, and a rule based on your model. Respect the limit of 12 changes a week, and report cost and failures.
10. Answer the buyer's question: is Rudrani really cheaper when its shorter life is counted?
11. Write a model card and a two-page note for the workshop manager with a rule that fits on a board.
12. Bring your internship report and slides up to date: add a section on this project (what was asked, what you did, the result, what went wrong and what you learned), refresh the introduction and conclusion, and practise the talk. The guide says how the length grows with each project. Follow internship_report_guide.md.

## Deliverables

- Public GitHub repository with code or notebooks (outputs visible), tests and a README
- data_log.md and your tested Kaplan-Meier function
- Survival curves with ranges, and the comparison with the wrong method
- model_report.md with the time-based test, the effect of each factor and a calibration chart
- policy_replay.csv with cost and failures for the three policies
- model_card.md and workshop_note.pdf (two pages) with the rule
- internship_report (PDF or .md) and slides, updated with this project, in the same place as the rest of your work

## How to submit

Put everything in one public GitHub repository. Open the link in a private or incognito window to check that it opens without signing in. Paste the link into the Task 5 box on your Torodo dashboard. Do not upload files to Torodo. A person reviews every submission within 24 hours. If something needs fixing, you'll get specific notes and can resubmit.

## Acceptance criteria

Your reviewer will check:

1. The repository opens without a login, the tests pass and the results can be rerun from the README.
2. All 710 records are used, and the rows with reversed dates are corrected and listed.
3. The Kaplan-Meier function matches the hand example and a library, and the middle life for each part and supplier is within 5% of the reviewer's figures.
4. The report shows how dropping unfinished records changes the answer, and why.
5. The test uses parts fitted after the training period, with a ranking score and a calibration chart.
6. The best change age for each part and supplier comes from the cost formula, with a range and a check of how much a wrong age would cost.
7. The note gives one clear rule that respects the weekly limit, compares it with today's practice and states what could make it fail.
8. The internship report has a section on this project with its result and an honest account of what went wrong, and the slides cover it in a talk of five to eight minutes.

## Self-check before you submit

- What does your curve say at day 60 in the hand example, and why?
- Which of your inputs would not be known on the day a part is fitted?
- Does your rule still win if a failure costs 30% less?
- How many changes does your rule ask for in its busiest week?
- Could a fitter explain the rule to a new fitter?

## Tools

Free tools only: Python 3 with pandas and matplotlib, or R, in VS Code, Jupyter or Google Colab. Google Sheets or LibreOffice are fine for small tables. Git and a free GitHub account. lifelines or scikit-survival for the models.

---

Data notice: all data is synthetic and created for Torodo. Tantuvi Textiles, its looms, suppliers, cloth images and every person, number and record in this kit are fictional.
