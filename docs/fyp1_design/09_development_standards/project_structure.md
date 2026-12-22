# Where work belongs

Paths in this table start at the FYP1 workspace root.

| Location | Purpose |
| --- | --- |
| docs/current_progress (`docs/current_progress`) | Initial FYP1 progress report and academic scope |
| [docs/fyp1_design](../README.md) | Product, design, standalone Flutter architecture, AI pipeline, and testing decisions |
| assets/receipt_images (`assets/receipt_images`) | Existing scanner inputs and prior output illustrations |
| **`pocketledger_mobile/`** | **Target standalone offline Flutter mobile application for FYP1 (and continued in FYP2)** |
| `ml/` | Offline Python training, calibration, benchmark, and ONNX export pipeline (exports `receipt_hybrid_v2.onnx` into `pocketledger_mobile/assets/models/`) |
| project_versions/p2_rapidocr 2 (`project_versions/p2_rapidocr 2`) | Historical Python RapidOCR baseline and archived benchmark results |
| project_versions/module1 (`project_versions/module1/README.md`) | Earlier Capacitor Android prototype (historical reference only) |

FYP2 extends the **exact same `pocketledger_mobile/` Flutter codebase and SQLite database** via ordered migrations — no second rewrite repository is needed.

Follow the [planned Flutter directory tree](../TECHNICAL_DEVELOPMENT_PLAN.md#31-development-directory) when implementation begins. Bundle all fonts, icons, offline OCR assets, and fine-tuned ONNX weights inside `assets/` for airplane-mode execution.

| `pocketledger_mobile/` directory | Ownership |
| --- | --- |
| `lib/app/` | Material 3 theme tokens, `ThemeExtension`, M3 `Curves`, and adaptive `go_router` navigation |
| `lib/domain/` | Pure Dart immutable DTOs (`int *_sen`), calendar math, fixed-point money parser, and SHA-256 deduplication |
| `lib/application/` | `ReceiptScannerService`, `ExpenseLedgerService`, `FundingService`, `BudgetService`, `SemesterService` |
| `lib/data/` | `sqflite` helper, app-private UUID receipt storage, background `Isolate` pipeline, `ReceiptExtractor` (`M0`/`M2`) |
| `lib/features/` & `lib/widgets/` | Mobile-first screens, `CustomPainter` Spending Donut, persistent `ScrollController` pill strips, `InteractiveViewer`, bottom sheets |
| `assets/models/` | Bundled `receipt_hybrid_v2.onnx` (`103.7 KB`) & `calibration_v2.json` |
| `migrations/` | Ordered SQLite schema revisions (`001_initial_schema.sql`, FYP2 `002_*.sql`, …) |
| `test/` & `integration_test/` | Pure Dart unit tests, `sqflite_common_ffi` DB tests, widget tests, and airplane-mode device tests (`F1–F24`) |

When a design decision changes, update the relevant requirement and associated test case together. Keep screenshots in the [reference library](../03_design_references/README.md) and evaluation results alongside their research notes.
