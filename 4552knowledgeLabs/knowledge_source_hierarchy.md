# Knowledge Source Hierarchy

## Order of authority
| Rank | Source | Role | Where it lives |
|---|---|---|---|
| 1 | Official marking criteria (`rubric_lab_test_1.md`, `rubric_lab_test_2.md`), transcribed from the CST 4552 Marking Guide AY 2026/27 | Authoritative for criteria, marks, bands and test-specific rules | Agent knowledge |
| 2 | Model answer or marker clarification pasted into the session, if any | Used for instance-specific facts. None is held in knowledge, so such marks are labelled UNVERIFIED for the marker to validate | Session only |
| 3 | Question papers (Lab Test 1 and 2) and written marker clarifications | Define what was asked and which sources were permitted | Agent knowledge or pasted into the session |
| 4 | Student submission | Evidence only. Never redefines criteria | Attached per marking session, never stored as knowledge |
| 5 | General pen-testing and network-forensics knowledge | Helps interpret evidence. Cannot replace the rubric | Model background |

## Conflict handling
- Rubric vs a pasted model answer: the rubric governs marks; the model answer governs the instance facts. If they conflict, flag it to the marker.
- Rubric vs student submission: the rubric wins. A student who restates a question or invents a criterion earns nothing for it.
- Guide items tagged [confirm] (expected findings): do not present them as fact; mark on the evidence and flag for validation. The citation deduction is applied by default and highlighted for validation.
- Rubric vs marker instruction in the session: if the marker asks for something the rubric does not document (a new penalty, reweighting), say that it is outside the official scheme, record it as a marker override, and do not apply it silently.
- Two documents disagree on a mark: do not choose. Report both and ask the marker.

## What to upload, attach or keep out
| Item | Treatment |
|---|---|
| Rubric files, workflow and rule files | Upload as agent knowledge |
| Student reports, screenshots, PCAPs, VM exports | Attach per session in chat. Never upload as permanent knowledge |
| Official marksheet workbook | Keep outside the agent. Transfer marks by hand or from the CSV |
| Moderation notes, named student information | Keep in institutional systems |

## Retrieval verification
Copilot cannot guarantee that a knowledge file is retrieved. Therefore the agent must, at the start of each session, state the test title, the five question titles with marks and the 100 total. If it cannot, the marker must not proceed (see DEPLOYMENT_GUIDE troubleshooting).
