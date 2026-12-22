# Development sequence

The role split follows report Appendix B (`docs/current_progress/FYP 1.pdf`, p. 31). Ameer leads the Flutter screens, Spending Donut, aid and budgeting. Tengku leads the background `Isolate` scanner/ONNX pipeline, `sqflite` data model, duplicate checks and system testing. Both review the shared Dart service contracts.

| Stage | Work | Evidence before progressing |
| --- | --- | --- |
| Requirements | Confirm the five features, student scenarios, standalone Flutter mobile constraint, file formats and funding rules | Trace each requirement to a user story and acceptance case (`F1–F24`) |
| Design | Review visual references, connect screen states, agree on the SQLite schema and Dart service contracts | Walk through the RM28.50 purchase and RM500 payment using the mobile wireframes |
| Foundation | Create `pocketledger_mobile/`, bundle `assets/models/receipt_hybrid_v2.onnx`, set up `sqflite` and pure Dart term/category creation | A new 14-week semester survives app force-close and relaunch |
| First end-to-end expense | Implement manual entry, shared validation, atomic posting, Spending Donut and dashboard aggregation | One purchase updates actual spending once, including after a double-tap retry |
| Receipt integration | Wire camera/gallery/PDF picker, background `Isolate` preprocessing, offline OCR + `M2` ONNX extractor, `InteractiveViewer` Review and duplicate detection | Save a corrected receipt in airplane mode and block its repeated import |
| Funding and budget | Complete `Mark received` partial-payment sheets, persistent `ScrollController` 14-week strip, category limits, overspending and rollover | Reconcile the fixture, test boundaries and retry a partial payment |
| Verification | Run [the test plan](../08_testing/test_plan.md) (`F1–F24`), including physical-phone airplane-mode checks (`F18`, `F23`) and adaptive/lifecycle tests (`F24`) | Recorded APK results, device timings and repeatable offline demo |
| Documentation | Update the report with phone screenshots, measured mobile & ML benchmarks, and updated standalone Flutter architecture diagrams | Reconcile report §3.6, diagrams and the delivered FYP1 feature list |

## Direct continuation into FYP2

Because FYP1 is delivered directly as a standalone offline Flutter mobile app, **FYP2 requires no platform rewrite**. Evolve the same `pocketledger_mobile/` codebase and SQLite database through ordered migrations (`002_*.sql`, …) to add Academic Commitments, QR/Bank Import Automation, Essential Reserves, Safe-to-Spend & Financial Runway, Weekly Check-in & Smart Alerts, and optional SQLCipher encryption/biometric lock. [Standalone Flutter architecture](../06_system_architecture/system_architecture.md)
