# Research for FYP1 design decisions

[Post-prototype visual and interaction review](post_prototype_ux_review.md) captures historical v3 UX findings from testing the early v2 build (consumer language, spending donut dashboard, smooth app-shell scrolling and motion) now implemented natively in the v5 standalone Flutter mobile app.

[Receipt AI fine-tuning plan](../07_ai_pipeline/vlm_finetuning_plan.md) and [ML evaluation protocol](../07_ai_pipeline/evaluation_metrics.md) define the v4 training strategy (executed offline in Python `ml/` to export bundled ONNX weights for on-device Flutter inference) on `amohseni/receipt_VLM_information_extraction` (`870` train / `97` test Malaysian thermal receipts) and formal Accuracy, Precision, Recall, F1, ANLS, CER, and ECE benchmarks.

[Student routines, device choices and motivation](student_device_and_motivation.md) reviews the five-feature MVP, explains the 14-week calendar decision and proposes the next usability tests.

## Student needs and scope

The report describes students who receive irregular payments and pay campus vendors by cash or QR. It compares MAE, myPTPTN, Money Manager, Spendee and Expensify across semester budgeting, OCR, payment entry and categorization. Its student survey results are still pending. The following design choices come from the project brief and the team's existing tests. Problem description and scope, pp. 11–14 (`docs/current_progress/FYP 1.pdf`, p. 11) · Comparison, pp. 16–18 (`docs/current_progress/FYP 1.pdf`, p. 16) · Survey status, p. 22 (`docs/current_progress/FYP 1.pdf`, p. 22)

| Need | Design response | Question to test |
| --- | --- | --- |
| Funding can arrive in stages | Separate available cash from expected aid. Display the date and amount of each payment. | Can students explain why a pending loan has no effect on cash today? |
| Campus stalls may issue no receipt | Offer manual entry from the dashboard. | Can a student log lunch without opening the scanner? |
| Expenses span an academic term | Show the selected week in a 14-week plan and link totals to individual expenses. | Can a student identify which purchases put food spending over plan? |
| A second upload can inflate spending | Show the existing purchase in the duplicate prompt. | Can students tell a repeated upload from two purchases of the same amount? |

## What the existing scanner tests tell us

The saved RapidOCR v2 run has 20 inputs and 19 distinct files by byte content. Inputs 10 and 12 are identical. The median recorded time was about 6.21 seconds per fresh worker. These measurements describe the archived run. Benchmark data (`project_versions/p2_rapidocr 2/benchmark.json`) · Test notes and per-receipt outputs (`project_versions/p2_rapidocr 2/RAPIDOCR_RESULTS.md`)

| Observed result | Implication for the design |
| --- | --- |
| 11 of 20 inputs passed arithmetic checks. Eight of those 11 still carried at least one flag, including missing optional details. | Show which fields need attention. Distinguish required corrections from optional metadata. |
| Inputs 2, 17 and 18 had no extracted total. | Leave the total blank and give the student an obvious way to enter it. |
| Input 16 balanced at RM89.85 despite a misread subtotal. | Keep the original visible even after an arithmetic pass. Show subtotal conflicts beside the amount. |
| The test notes record RM91.75 extracted for a printed RM97.75 on input 20. | Make the total easy to compare and correct before saving. |
| Two input files were identical. | Use them to test reopening a draft and blocking a second confirmed expense. |

The earlier Tesseract analysis (`docs/01_CURRENT_VERSION_ISSUES_AND_TESSERACT_LIMITATIONS.md`) and pipeline review (`docs/03_MODULE1_PM_MEETING_UPDATE_AND_PIPELINE.md`) document difficulties with faded characters, noise and multiline items. Preserve image zoom, the original view and editable item rows during visual design.

## Research still needed

Use the [worked example](../DESIGN_REQUIREMENTS.md) for a short usability session. Ask a student to find today's available balance, fix a receipt total, record a lunch without a receipt and mark a partial payment received. Ask what changed after each step. Observe whether they complete it without prompting and where they hesitate.

Save future survey summaries and usability notes in this folder. For each observation, record the date, anonymous participant code, task, observed behaviour, proposed design change and retest result. Keep proposed changes separate from observed behaviour so the team can trace each decision back to its evidence.
