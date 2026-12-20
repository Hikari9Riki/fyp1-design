# PocketLedger AI · FYP1 product requirements

A student should be able to record a purchase once, correct any scanning errors and immediately see what remains for the semester. For FYP1, demonstrate all five journeys through a mobile-first Flask web prototype running locally on a laptop. The final application will run independently on a phone using Flutter and Dart. All five features are required. [Five-feature brief](../5%20features%20for%20fyp1.jpg) · Report §§1.4–1.5 (`docs/current_progress/FYP 1.pdf`, p. 13)

| ID | Requirement | Where the student sees it | Acceptance cases |
| --- | --- | --- | --- |
| R1 | Read JPG, PNG and PDF receipts locally with OpenCV and RapidOCR. Return an editable draft. | Scan and receipt preview | F1–F4, F18, F24 |
| R2 | Review uncertain fields, enter purchases manually and edit existing expenses during an open semester. | Review, manual entry and expenses | F4–F5, F14, F17, F20–F21 |
| R3 | Check file and purchase identities on every save. Allow a verified second purchase with distinguishing evidence and a reason. | Existing expense or comparison prompt | F6–F9, F22 |
| R4 | Track PTPTN, scholarships, zakat, family support and wages. Count money when received. | Funding and dashboard | F10–F12 |
| R5 | Track 14 consecutive budget weeks including holidays. Recalculate affected totals immediately and roll unused funds over once. | Setup, dashboard, budget and term closure | F13–F16, F19 |

Case IDs follow [technical plan §12.1](../TECHNICAL_DEVELOPMENT_PLAN.md). Use [acceptance criteria](../08_testing/acceptance_criteria.md) to record release evidence.

## Quality requirements

- After setup, disconnect the laptop from the Internet. The browser and Flask service run on the same computer. Verify receipt extraction and persistence locally.
- Saved records survive a restart. Failed submissions preserve the form for correction and leave totals consistent.
- A student can complete manual entry using a keyboard or touch. Each error identifies the field and the recovery action.
- Measure scan latency on the demo laptop. Benchmark the final Flutter build separately on a physical phone.
- For FYP1, run F24 in the browser at narrow and wide widths. Reserve F23 for the standalone Flutter build.

## Boundaries

FYP1 handles QR-only purchases through manual entry. Automated bank imports, screenshot extraction, reserves, runway estimates, commitments and weekly alerts are FYP2 work. Figure 7 contains additional ideas beyond the current feature brief.

Partial disbursements and equal weekly allocations are proposed behaviours. Validate them in student sessions.
