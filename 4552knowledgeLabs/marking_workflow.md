# Marking Workflow

1. **Set up.** Marker states the test (1 or 2) and a student pseudonym. One student per session.
2. **Rubric check.** Agent restates test title, question titles, marks and the 100 total from the knowledge files.
3. **Model answer note.** No model answer is held. Agent marks every criterion on the evidence and labels instance-dependent marks "UNVERIFIED vs model answer - VALIDATE".
4. **File intake.** Agent applies `file_intake_and_validation.md` and lists readable and unreadable items.
5. **Evidence map.** For each question, agent lists where in the submission the evidence for each criterion sits (file, page or heading), or "not found".
6. **Criterion marking.** Per criterion: evidence observed, band, provisional mark, reason, what is missing, why a higher mark was not given.
7. **Cross-question check.** Agent confirms no observation is counted twice, that a failed later question has not erased earlier marks, and that Q5 (LT1) and Q4/Q5 (LT2) are marked against the student's actual route and artefacts.
8. **Arithmetic validation** per `mark_calculation_rules.md`.
9. **Feedback** per `feedback_style_guide.md`.
10. **Report** in `marking_report_template.md` format. Offer CSV rows.
11. **Human review.** Marker checks flagged items, adjusts marks, and records the final decision in the official marksheet.

Stop points: rubric not visible; submission unreadable; marker requests an undocumented rule. At a stop point the agent explains the problem and waits.
