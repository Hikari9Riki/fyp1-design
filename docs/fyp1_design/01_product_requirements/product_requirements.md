# PocketLedger AI · FYP1 product requirements

A student should be able to record a purchase once, correct any scanning errors and immediately see what remains for the semester. **FYP1 delivers all five journeys directly inside a 100% standalone offline Flutter mobile application** (Dart + Material 3 + on-device SQLite + background `Isolate` OCR & bundled fine-tuned ONNX model) running on a smartphone with no laptop server required. FYP2 extends the exact same Flutter codebase. All five features are required. [Five-feature brief](../5%20features%20for%20fyp1.jpg) · Report §§1.4–1.5 (`docs/current_progress/FYP 1.pdf`, p. 13)

| ID | Requirement | Where the student sees it | Acceptance cases |
| --- | --- | --- | --- |
| R1 | Read JPG, PNG and PDF receipts on-device offline via background `Isolate` preprocessing, offline OCR boxes and bundled fine-tuned ONNX extraction. Return an editable draft. | Scan and receipt preview | F1–F4, F18, F23–F24 |
| R2 | Review uncertain fields, enter purchases manually and edit existing expenses during an open semester. | Review, manual entry and expenses | F4–F5, F14, F17, F20–F21 |
| R3 | Check file and purchase identities on every save. Allow a verified second purchase with distinguishing evidence and a reason. | Existing expense or comparison prompt | F6–F9, F22 |
| R4 | Track PTPTN, scholarships, zakat, family support and wages. Count money when received. | Funding and dashboard | F10–F12 |
| R5 | Track 14 consecutive budget weeks including holidays. Recalculate affected totals immediately and roll unused funds over once. | Setup, dashboard, budget and term closure | F13–F16, F19 |

Case IDs follow [technical plan §12.1](../TECHNICAL_DEVELOPMENT_PLAN.md). Use [acceptance criteria](../08_testing/acceptance_criteria.md) to record release evidence.

## Quality requirements

- After installation, turn on airplane mode on the smartphone with any laptop switched off. UI, receipt extraction, and SQLite persistence all run 100% locally on the device (`F18`, `F23`).
- Saved records and unconfirmed drafts survive app backgrounding, rotation, and force-close restarts. Failed submissions preserve the form for correction and leave totals consistent.
- A student can complete manual entry and receipt review via touch, external keyboard, or screen reader, up to `200%` text scaling. Each error identifies the field and the recovery action.
- Measure warm on-device scan latency and memory on the physical demo smartphone (alongside offline desktop batch ML evaluation on `hf_test` and `campus_ood`).
- **All acceptance cases `F1–F24` belong to FYP1**, including standalone airplane-mode verification (`F23`) and adaptive Flutter layout & lifecycle resilience (`F24`).

## Boundaries

FYP1 handles QR-only purchases through manual entry. Automated bank imports, screenshot extraction, reserves, runway estimates, commitments and weekly alerts are FYP2 work. Figure 7 contains additional ideas beyond the current feature brief.

Partial disbursements and equal weekly allocations are proposed behaviours. Validate them in student sessions.
