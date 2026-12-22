# PocketLedger AI · FYP1 design folder

Design a mobile-first app that helps a Malaysian university student answer two questions. How much money has actually arrived, and how does this week's spending compare with the 14-week plan?

| Start here | What it contains |
| --- | --- |
| [Design requirements](DESIGN_REQUIREMENTS.md) | Student journeys, screen contents, interactions, edge cases and a worked example for mockups |
| [Design references](03_design_references/) | Drop screenshots and inspiration images here. The [reference list](03_design_references/README.md) identifies the most useful examples to collect. |
| [Research notes](02_research/README.md) | Findings from the report and receipt tests, links to the evidence and questions for student testing |
| [Technical development plan](TECHNICAL_DEVELOPMENT_PLAN.md) | Architecture, scanner, data model, calculations, routes, team responsibilities and acceptance tests |
| FYP1 progress report (`docs/current_progress/FYP 1.pdf`) | Scope in §§1.4–1.5, requirements in §3.3, system diagrams in §§3.4–3.5 and planned screens in §3.6 |

## Design v5 direction · 22 December 2026

Following supervisor review confirming that **FYP1 must be demonstrated as a mobile application rather than a website**, v5 redesigns the FYP1 deliverable as a **100% standalone offline Flutter mobile application** (Dart + Material 3 + on-device SQLite + background `Isolate` OCR & bundled fine-tuned ONNX model `assets/models/receipt_hybrid_v2.onnx`). No laptop server or internet connection is required during the demo. All v3 consumer UX rules, v4.1 smooth in-place Expenses filter strips, and v4 fine-tuning/evaluation gates carry directly onto the phone, and **FYP2 extends the same Flutter codebase** with zero rewrite. See the [standalone Flutter architecture](06_system_architecture/system_architecture.md).

## Design v4 direction · 21 December 2026

With the v3 consumer UI approved, v4 adds a complete **Receipt AI Fine-Tuning Plan** grounded in [amohseni/receipt_VLM_information_extraction](https://huggingface.co/datasets/amohseni/receipt_VLM_information_extraction) (`870` train / `97` test Malaysian thermal receipts) and a formal **ML Evaluation Protocol** defining Accuracy, Precision, Recall, F1, Macro/Micro-F1, ANLS, CER, ECE, latency, and memory promotion gates. Training and batch evaluation run offline in Python (`ml/`), exporting quantized ONNX weights directly into Flutter `assets/models/`. See [fine-tuning plan](07_ai_pipeline/vlm_finetuning_plan.md) and [ML evaluation protocol](07_ai_pipeline/evaluation_metrics.md).

## Design v3 direction · 21 December 2026

Following testing of the early v2 build, v3 removes developer jargon, CLI commands and verbose prose from student screens, adds a **Spending Donut Chart** and category icon badges to Home, upgrades mobile layout to a smooth **app-shell viewport** with horizontal pill strips and bottom sheets, and introduces subtle GPU-composited Material 3 motion. v5 implements every one of those UX decisions natively in Flutter (`SafeArea`, `Scaffold`, persistent `ScrollController` strips, `CustomPainter` donut, and `showModalBottomSheet`). See [Post-prototype visual and interaction review](02_research/post_prototype_ux_review.md) and the updated [wireframes](05_user_experience/wireframes/README.md).

## Confirmed design decisions · 22 December 2026

**FYP1** delivers all five features directly in an installable **standalone offline Flutter mobile app** (Android target device / emulator, adaptive to split-screen and tablet widths), passing all acceptance cases **`F1–F24`** including airplane-mode phone verification (`F18`, `F23`) and adaptive/lifecycle resilience (`F24`). **FYP2** extends the same Flutter codebase and SQLite database via versioned migrations. See the [standalone Flutter architecture](06_system_architecture/system_architecture.md). Budget weeks run continuously through holidays. Students can verify genuine repeat purchases and edit saved expenses during an open semester. See the [phone flows](05_user_experience/wireframes/README.md) and [acceptance cases F1–F24](08_testing/test_cases.md).

## Historical reference baseline

The earlier RapidOCR v2 Python prototype (`project_versions/p2_rapidocr 2/README.md`) and progress report (`docs/current_progress/FYP 1.pdf`) serve as historical research and offline desktop ML experimentation tooling (`ml/`). The FYP1 student-facing application itself is standalone Flutter/Dart, adding on-device camera/gallery/PDF input, explicit review and confirmation, manual entry, duplicate resolution, student funding and a 14-week semester budget. Use the five features on pages 13 and 21–22 of the report to decide what belongs in the first release.

## Design review

Start with the [five-feature image](5%20features%20for%20fyp1.jpg) and the [first wireframes](05_user_experience/wireframes/README.md). Follow one RM28.50 receipt through review, confirmation and a repeat upload. Then record a RM500 partial aid payment. The available balance should move from RM950.00 to RM921.50 and finally RM1,421.50.

The layout and palette are proposals. Add your screenshots in [03_design_references](03_design_references/README.md), starting with [dashboard](03_design_references/dashboard/) and [receipt review](03_design_references/receipt_scanner/). Student feedback and integrated test results are pending.

## Directory map

| Section | Documents |
| --- | --- |
| 01 · Product requirements | [Five requirements](01_product_requirements/product_requirements.md) · [Student scenarios](01_product_requirements/user_personas.md) · [User stories](01_product_requirements/user_stories.md) |
| 02 · Research | [Existing evidence](02_research/README.md) · [Competitors](02_research/competitor_analysis.md) · [Student sessions](02_research/user_research.md) · [Technical experiments](02_research/technical_research.md) |
| 03 · Design references | [Image folders and collection guide](03_design_references/README.md) |
| 04 · Design system | [Colours](04_design_system/colours.md) · [Type](04_design_system/typography.md) · [Spacing](04_design_system/spacing.md) · [Components](04_design_system/components.md) · [Motion](04_design_system/animation.md) |
| 05 · User experience | [Navigation](05_user_experience/information_architecture.md) · [Journeys](05_user_experience/user_flows.md) · [Screen specifications](05_user_experience/screen_specifications.md) · [Wireframes](05_user_experience/wireframes/README.md) |
| 06 · System architecture | [Standalone Flutter architecture](06_system_architecture/system_architecture.md) · [Database](06_system_architecture/database_design.md) · [Service contracts](06_system_architecture/api_specification.md) · [Business rules](06_system_architecture/business_logic.md) |
| 07 · AI pipeline | [Preprocessing](07_ai_pipeline/preprocessing.md) · [Extraction](07_ai_pipeline/ocr_extraction.md) · [Validation](07_ai_pipeline/receipt_validation.md) · [Fine-tuning](07_ai_pipeline/vlm_finetuning_plan.md) · [Evaluation](07_ai_pipeline/evaluation_metrics.md) |
| 08 · Testing | [Test plan](08_testing/test_plan.md) · [24 cases](08_testing/test_cases.md) · [Acceptance criteria](08_testing/acceptance_criteria.md) |
| 09 · Development standards | [Coding conventions](09_development_standards/coding_standards.md) · [Project structure](09_development_standards/project_structure.md) · [Roadmap](09_development_standards/development_roadmap.md) |
