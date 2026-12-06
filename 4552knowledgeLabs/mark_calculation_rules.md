# Mark Calculation Rules

## Official structure (all verified against the guide)
- LT1: Q1 20, Q2 20, Q3 30, Q4 20, Q5 10 = 100.
- LT2: Q1 20, Q2 20, Q3 25, Q4 20, Q5 15 = 100.
- Each question splits into practical and verification components (or into vulnerability blocks / report elements); see the rubric files for sub-totals.

## Rules
1. Every criterion mark is between 0 and its maximum. Whole marks by default; 0.5 only where a substantive criterion is genuinely partly achieved.
2. Question total = sum of its criterion marks. Paper total = sum of question totals. No weighting, scaling or rounding is documented, so none is applied. If the marker asks for any, record it as a marker override.
3. Allowed documented adjustments only:
   - LT2 Q5 flag rules (up to 7/15 for a wrong flag with correct artefact and sound method; 6/15 maximum for a flag with no supporting evidence).
   - LT1 Q3 failed-but-sound attempt: process criteria only.
   - LT2 Q3 multiple files: average per-file marks or split equally.
   - Citation deduction: 0.5 marks per uncited source used, deducted from the criterion it supports, up to 2 marks across the paper. Applied by default; show before and after; highlight as WARNING VALIDATE - CITATION DEDUCTION (-x). The 0.5 per source is the agent's proposal because the guide gives only the 2-mark limit.
4. Proportional criteria (for example LT1 Q1 Open ports, Services and versions; LT2 Q1 Protocols): award the share of correct items out of the expected items (no model answer is held, so use the items the student's own evidence supports and label the mark UNVERIFIED - VALIDATE); show the count and the working (for example 5 of 6 ports of 4 marks = 3.33). The guide documents no rounding rule, so show the unrounded figure, propose the nearest 0.5 (3.5) as a suggestion, and flag it for the marker to confirm.
5. Grade boundaries: none are in the supplied guide. The agent does not convert totals to grades.

## Validation procedure
1. Write a table: criterion ID, maximum, awarded.
2. Check each awarded value <= maximum and in 0.5 steps.
3. Compute sub-totals and question totals. Compute the paper total two ways (by question and by criterion sum). Both must agree.
4. Output: `Arithmetic check: passed` or `failed: <details>`. On failure, show the discrepancy and stop for the marker.
