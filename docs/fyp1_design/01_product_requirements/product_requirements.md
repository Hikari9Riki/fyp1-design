# PocketLedger AI · FYP1 product requirements

A student should be able to record a purchase once, correct any scanning errors and immediately see what remains for the semester. The current release runs locally in a laptop browser, with a layout that also fits a phone-sized window. All five features are required. [Five-feature brief](../5%20features%20for%20fyp1.jpg) · Report §§1.4–1.5 (`docs/current_progress/FYP 1.pdf`, p. 13)

| ID | Requirement | Where the student sees it | Acceptance cases |
| --- | --- | --- | --- |
| R1 | Read JPG, PNG and PDF receipts locally with OpenCV and RapidOCR. Return an editable draft. | Scan and receipt preview | F1–F4, F18 |
| R2 | Highlight uncertain fields, allow corrections and offer quick manual entry. Save only on confirmation. | Review, manual entry and expenses | F4–F5, F14, F17 |
| R3 | Check file and reviewed transaction hashes against SQLite. Prevent double-counting on reupload, correction and retry. | Existing expense or comparison prompt | F6–F9 |
| R4 | Track PTPTN, scholarships, zakat, family support and wages. Count money when received. | Funding and dashboard | F10–F12 |
| R5 | Show 14 weeks of planned and actual spending by category. Update after every save and carry unused funds into the next semester once. | Setup, dashboard, budget and close-term preview | F13–F16 |

Case IDs follow [technical plan §12.1](../TECHNICAL_DEVELOPMENT_PLAN.md). Use [acceptance criteria](../08_testing/acceptance_criteria.md) to record release evidence.

## Quality requirements

- A student can scan and save with networking disabled after installation. Receipt data stays on the local computer.
- Saved records survive a restart. Failed submissions preserve the form for correction and leave totals consistent.
- A student can complete manual entry using a keyboard or touch. Each error identifies the field and the recovery action.
- Compare scan times on a documented CPU laptop. The proposed warm median target is below ten seconds. Report actual results separately.
- Test desktop and narrow layouts. Use local assets and verify installation on each OS before claiming support.

## Boundaries

FYP1 handles QR-only purchases through manual entry. Automated bank imports, screenshot extraction, reserves, runway estimates, commitments and weekly alerts are FYP2 work. Figure 7 contains additional ideas beyond the current feature brief.

Partial disbursements, a reviewed exception for distinct purchases with matching details and equal weekly allocations are proposed behaviours. Test each with students before finalizing the interaction.
