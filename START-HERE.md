# Start here: Task 5, Part Lifetime (Survival) Analysis

This is all you need for your certificate. `README.md` describes the full project. It is optional, for those who want to do more.

## Steps

1. **Read the idea.** Read unfinished_lives.md. A part that still runs has an unfinished life. Say in two sentences why you may not leave these parts out.
2. **Open the parts.** Load part_lives.csv in Google Colab. Work out the life of each part in days. Remove rows where the dates are in the wrong order and count them.
3. **Mark failed or not.** Add a column: 1 if the part failed, 0 if it was removed for another reason or still runs.
4. **Draw the survival curve.** Use KaplanMeierFitter from the lifelines library. Draw one curve for each supplier.
5. **Read the curve.** For each supplier: after how many days are half of the parts gone?
6. **Show the wrong way.** Take the simple average of the failed parts only. How far is it from the result of the curve? Why?
7. **Think about money.** costs.csv shows the cost of a planned change and of a failure. Would you change parts at 60, 90 or 120 days? Compare the three with a simple estimate.
8. **Give advice.** In 8 to 12 sentences for the workshop: which supplier, and when should a part be changed?

## What you submit

- A link to your Colab notebook, with the curves visible
- Your advice for the workshop, in the same place

Write this title at the top of your work: **Task 5: Part Lifetime (Survival) Analysis**

Paste one link that opens without signing in into Task 5 on your Torodo dashboard. More links go into the note for your reviewer.

## What your reviewer looks for

- Parts that did not fail are kept and marked.
- The curves of the suppliers are in one chart.
- Three change times are compared with their costs.
