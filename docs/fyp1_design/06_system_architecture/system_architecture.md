# Standalone Flutter mobile architecture

## FYP1 standalone offline mobile app

Following supervisor review, **FYP1 delivers all five agreed features directly in a 100% standalone offline Flutter & Dart mobile application** (target Android smartphone / emulator, adapting cleanly to foldable/split-screen and tablet widths). Flutter screens call local Dart application services. Image/PDF decoding, preprocessing, offline OCR, bundled fine-tuned ONNX inference, validation, and accounting all execute directly on the phone. `sqflite` SQLite and receipt originals stay in app-private storage. **No laptop server or internet connection is used at runtime.**

Use live phone camera capture, local gallery JPG/PNG import, or local PDF selection. When camera permission is denied, keep gallery, PDF picker, and manual entry available. Verify the installed APK in airplane mode with any laptop switched off (`F18`, `F23`).

| Layer | Input | Output and responsibility |
| --- | --- | --- |
| Flutter Material 3 UI | Student touch / keyboard / screen-reader actions | Render screens, Spending Donut (`CustomPainter`), persistent `ScrollController` pill strips, `InteractiveViewer` receipt zoom, bottom sheets and concise errors |
| Feature Controllers | UI events & route parameters | Hold transient screen state (`ExpensesFilterState`, unsaved draft edits), preserve scroll offsets across filter taps |
| Background `Isolate` Scanner | Validated local JPG/PNG/PDF path | Decode & rasterize (`pdfrx` / `pdfx`), preprocess, run offline OCR boxes + bundled `assets/models/receipt_hybrid_v2.onnx` (`M2`), return `schema_version = 1` draft JSON |
| Expense Ledger Service | Confirmed integer-sen fields & optional receipt ID | Validate rules, check three-tier duplicate keys and commit/edit one expense atomically inside `db.transaction(...)` |
| Funding Service | Expected aid or actual disbursement | Maintain pending and received amounts, including atomic partial-payment splits |
| Budget Service | Selected semester & as-of date | Aggregate committed records separately per table by week and category |
| On-device SQLite & Storage | `sqflite` records + app-private UUID files | Preserve drafts, confirmed expenses and original receipt evidence across backgrounding and restarts |

## Core reliability rules

1. Every camera, gallery, or PDF scan flows through one draft pipeline and always starts as **`draft`**. No scan can affect spending until explicit student confirmation.
2. Check the original file SHA-256 hash first, execute expensive image/PDF/OCR/ONNX processing inside a background `Isolate` **outside** SQLite write transactions, and deduplicate concurrent taps via unique `file_hash`, `request_id`, and `confirmed_identity`.
3. Use the exact same validation and confirmation service for scanned and manual purchases. Refresh dashboard totals and Spending Donut slices only after SQLite commit.
4. Bundle fonts, outline icons, offline OCR models, `assets/models/receipt_hybrid_v2.onnx` (`103.7 KB`), and `assets/models/calibration_v2.json` directly inside the app package. If model initialization fails, raise `OcrUnavailableException` and keep manual entry available.

## Offline Python ML training → bundled mobile ONNX handoff

Model training, dataset curation, calibration, and large-split batch evaluation run **offline in Python (`ml/`) on desktop / cloud GPU** — never on the phone and never required at runtime during the demo.

| Concern | Offline tooling (`ml/` — desktop/GPU) | Student-facing FYP1 app (`pocketledger_mobile/`) |
| --- | --- | --- |
| Training & evaluation | `amohseni/receipt_VLM_information_extraction` + `campus_ood` benchmark scripts | Not shipped in APK; consumes exported weights only |
| Model artifact | PyTorch / scikit-learn training + ONNX export + temperature calibration | Bundled `assets/models/receipt_hybrid_v2.onnx` + `calibration_v2.json` |
| Inference runtime | Python `onnxruntime` CPU/DirectML verification | On-device `onnxruntime` / `flutter_onnxruntime` inside a background Dart `Isolate` |
| Historical reference | `project_versions/p2_rapidocr 2` (early Python RapidOCR harness) | Superseded by native Flutter + Dart architecture |

## FYP2 continuity — zero rewrite

Because FYP1 already runs on standalone Flutter, Dart, and `sqflite`, **FYP2 extends the exact same codebase and SQLite database** via versioned schema migrations (`002_*.sql`, etc.) to add Academic Commitments, Receipt-to-Budget QR/Bank Automation, Essential Reserves, Safe-to-Spend & Financial Runway, Weekly Check-in & Smart Alerts, plus optional SQLCipher encryption and biometric unlock.

### Shared verification invariants

1. Preserve synthetic fixtures, reviewed receipt JSON, integer-sen amounts, dates, duplicate cases, and expected balances across desktop ML parity checks and on-device mobile tests.
2. Verify the core connected flow on the physical phone: start at `RM950.00`, save `RM28.50`, re-import the exact file, and edit the amount to `RM26.50` — expect `RM921.50` → `RM921.50` → `RM923.50`, with **one** expense throughout.
3. Run the [airplane-mode device verification](../08_testing/test_cases.md#flutter-device-verification) (`F18`, `F23`, `F24`) after installing the release APK with Wi-Fi and mobile data off and no laptop running.

[Architecture diagram and proposed layout](../TECHNICAL_DEVELOPMENT_PLAN.md#3-application-architecture) · [Database boundaries](database_design.md) · [Local service contracts](api_specification.md)
