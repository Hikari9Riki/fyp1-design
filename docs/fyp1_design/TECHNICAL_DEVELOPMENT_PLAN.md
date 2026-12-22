# PocketLedger AI — Technical development plan

Prepared 19 December 2026 for FYP1 implementation and FYP2 continuity.

## Current platform decision

**FYP1 deliverable — 100% standalone offline Flutter mobile application.** Following supervisor review confirming that FYP1 must be demonstrated as a mobile application rather than a website, **FYP1 delivers all five features directly in an installable Flutter & Dart mobile app** (target demonstration on a physical Android smartphone or Android emulator, adapting cleanly to split-screen and tablet widths). Capture, PDF rendering, preprocessing, OCR, fine-tuned ONNX extraction (`assets/models/receipt_hybrid_v2.onnx`), duplicate checks, expense recording, funding, and semester budgeting all run directly on the phone offline — with **no laptop server and no internet connection required** during the demo.

**FYP2 continuity — same Flutter codebase and SQLite database.** FYP2 extends the exact same Flutter application via versioned schema migrations to add the five advanced financial modules, eliminating any Flask-to-Flutter rewrite. See the [standalone Flutter architecture](06_system_architecture/system_architecture.md).

## 1. Project direction

PocketLedger AI is a privacy-first financial management application for Malaysian university students, initially targeting IIUM. Students may receive PTPTN, scholarships, zakat, family allowances and wages irregularly during a 14-week semester. The system combines receipt digitization with a verified expense ledger so that students can understand their available funds, expected aid, and spending against their semester plan.

The earlier FYP1 progress report (`docs/current_progress/FYP 1.pdf`, abstract and sections 1.3–1.5 and 3.3) originally described a local web application running Flask, SQLite, OpenCV, and RapidOCR on a laptop CPU. **Following supervisor review, FYP1 keeps all five core features, the five-table SQLite ERD, integer-sen accounting, and mandatory review-before-save workflow, but delivers them directly as a standalone offline Flutter mobile application** (Dart + Material 3 + `sqflite` + background `Isolate` OCR & bundled ONNX model). Five features form the FYP1 deliverable.

| FYP1 feature | Technical deliverable |
| --- | --- |
| AI Receipt Scanner | On-device camera/gallery/PDF decoding, preprocessing, offline OCR boxes and bundled fine-tuned ONNX receipt extraction in a background `Isolate` |
| Editable Digital Receipt | Draft receipt review, pinch-to-zoom source preview, highlighted uncertain fields, edit controls and manual expense entry |
| Duplicate Detection | SHA-256 file fingerprints, merchant-scoped invoice references and normalized transaction fingerprints checked atomically before commit |
| Student Funding Aid Tracker | Record aid sources, expected amounts, expected payment dates, actual receipt dates and pending/received status (including partial disbursements) |
| Smart Semester Budget | Semester setup, category allocations, Spending Donut Chart, 14-week planned versus actual spending, received-funds balance and rollover |

The semester budget and funding tracker are essential parts of the MVP. A successful OCR demonstration alone establishes only the first part of the system.

The report's scope section places academic commitments, QR and bank statement parsing, essential reserves, safe-to-spend forecasting and weekly alerts in FYP2. Figure 7 (pp. 27–28) also shows peer expense splitting, fee payment, reserves and well-being check-ins as an expanded product vision. Implementation of those flows should be scheduled through the later requirements process. The older master blueprint (`docs/pocketledger_ai_master_blueprint_full_code.md`) describes an earlier four-module mobile architecture with liability, reconciliation and tax features. Its receipt-ingestion work remains relevant, while the current report sets the FYP1 database and product boundaries.

The report specifies Waterfall, with requirements, logical design, implementation, verification and documentation as successive deliverables. The development phases below preserve that sequence and use tested integration milestones within implementation.

## 2. What exists in the workspace

The workspace contains historical OCR experiments, two early Capacitor/ML Kit Android prototypes, and offline Python ML training tooling. Treat `project_versions/p2_rapidocr 2` and the Python `ml/` scripts strictly as **historical reference implementations and offline desktop/cloud GPU model-training & benchmark tools** that produce the quantized ONNX weights bundled inside the FYP1 Flutter mobile app (`assets/models/receipt_hybrid_v2.onnx` + `assets/models/calibration_v2.json`).

| Component | Existing reference / experiment | Work required for FYP1 Flutter app |
| --- | --- | --- |
| Image quality and preprocessing | `p2_rapidocr 2/pipeline.py`: Laplacian variance, conservative perspective warp, blended CLAHE contrast | Port preprocessing stages and PDF rasterization (`pdfrx` / `pdfx`) into a background Dart `Isolate` with resource limits and parity tests |
| OCR and layout extraction | `p2_rapidocr 2/layout_parser.py`, `numbered_table.py`, and Python `ml/` hybrid ONNX model (`receipt_hybrid_v2.onnx`, `103.7 KB`) | Wire on-device offline OCR boxes (bundled ML Kit Latin or PP-OCR ONNX) + ONNX Runtime Mobile `M2` extractor and Dart `M0` fallback |
| Mobile receipt UI | Early `p2_rapidocr 2/templates/index.html` and Capacitor prototypes | Build native Flutter Material 3 screens (`Home`, `Expenses`, `Budget`, `Funding`, `Scan`, `Review`, `Manual`) with Spending Donut Chart and persistent filter strips |
| Staging | Historical `ingestion.sqlite3`: `scans(invoice, digest, payload)` table | Implement the five-table `sqflite` SQLite schema and draft-to-confirmed workflow |
| Deduplication | Historical `compute_dedup_keys()`, `ingest()` | Implement original-file SHA-256, merchant-scoped invoice IDs, and confirmed-field transaction hashes atomically in Dart + `sqflite` |
| Funding aid | Validated in earlier web prototypes | Implement `FundingService`, DB records, atomic partial-payment split, and `Mark received` bottom sheet |
| Semester budget | Validated in earlier web prototypes | Implement `BudgetService`, 14-week continuous calendar math, Spending Donut, category limits, and rollover |
| Android prototypes | `module1/` and `p2_rapidocr_android/` use Capacitor, a JavaScript parser and ML Kit | Historical reference examples for camera permission denial and offline behaviour; superseded by unified Flutter & Dart |
| Hosted experiment | `p2_rapidocr_host_test/`: Docker and reduced-memory CPU OCR settings | Historical reference only; FYP1 runs 100% locally on the smartphone |

The original `p2_rapidocr 2` upload routes called `ingest()` automatically into staging. Every scan in the Flutter app first creates a local **`draft`** and requires explicit student confirmation before affecting spending.

Previous experimentation established useful lessons. The failure analysis (`docs/receipt_extraction_methodology_and_failure_analysis.docx`) and Tesseract post-mortem (`docs/01_CURRENT_VERSION_ISSUES_AND_TESSERACT_LIMITATIONS.md`) identify the loss of spatial layout, multiline descriptions, decimals and faint thermal characters as common sources of error. The Module 1 meeting update (`docs/03_MODULE1_PM_MEETING_UPDATE_AND_PIPELINE.md`) proposes conservative enhancement, amount audits and duplicate checks.

The archived RapidOCR v2 benchmark (`project_versions/p2_rapidocr 2/RAPIDOCR_RESULTS.md`) reported 11 of 20 inputs passing the arithmetic audit (6.21 s median, 382.2–580.0 MB RSS on test laptop CPU; inputs 10 and 12 are byte-identical). Those historical figures serve as baseline context; final extraction accuracy and mobile latency must be measured on the target Android device using verified ground truth.

## 3. Application architecture

Use one **standalone offline Flutter mobile application**, with pure Dart domain and application services, a background `Isolate` for image/PDF processing and ML inference, and on-device `sqflite` SQLite plus app-private file storage for persistence. No laptop server, loopback HTTP port, or internet connection is used at runtime.

```mermaid
flowchart TD
    U["Student on smartphone (offline)"] --> UI["Flutter Material 3 Screens and Widgets"]
    UI --> ST["Feature Controllers / State Notifiers"]
    ST --> S["ReceiptScannerService"]
    S --> ISO["Background Dart Isolate"]
    ISO --> P["Image / PDF decoding and EXIF fix"]
    P --> CV["Preprocessing (sharpness, contrast)"]
    CV --> OCR["Offline OCR boxes + ONNX Runtime Mobile (M2)"]
    OCR --> R["Draft Receipt Parser and Audit"]
    R --> D["Editable receipt draft"]
    D --> UI
    ST --> E["ExpenseLedgerService (confirm or manual)"]
    E --> X["Validation and Duplicate Service"]
    ST --> F["FundingService"]
    ST --> B["BudgetService"]
    X --> DB[("On-device SQLite (sqflite)")]
    F --> DB
    B --> DB
    S --> FS["App-private receipt & preview storage"]
    DB --> B
    B --> UI
```

| Layer | Responsibility |
| --- | --- |
| Flutter UI & Widgets | Mobile-first Material 3 views, Spending Donut (`CustomPainter`), persistent filter strips, bottom sheets, `InteractiveViewer` receipt zoom, concise student copy |
| Feature Controllers | Hold transient UI state (`ExpensesFilterState`, `ScrollController`, unsaved draft edits), surface plain-language validation messages |
| Receipt Scanner Service & `Isolate` | Decode JPG/PNG/PDF, preprocess frames off the UI thread, invoke offline OCR + bundled `receipt_hybrid_v2.onnx` (`M2`), return `schema_version = 1` draft JSON |
| Expense Ledger Service | Validate confirmed integer-sen values, check three-tier duplicates, commit or edit expenses atomically in SQLite |
| Funding Service | Manage pending/received aid and atomic partial disbursements with idempotent `requestId` |
| Budget Service | Assign dates to the 14-week calendar, compute integer-sen aggregates, Spending Donut slices, and one-time rollover |
| Local Persistence (`sqflite`) | Versioned migrations, `PRAGMA foreign_keys = ON`, parameterized queries, atomic `db.transaction(...)` writes |
| App-Private Storage | Original receipt files and cached previews under `getApplicationDocumentsDirectory()` using generated UUID paths |

Enable `PRAGMA foreign_keys = ON` and a busy timeout on database initialization. Keep image decoding, PDF rasterization, OCR, and ONNX inference inside a background `Isolate` and **strictly outside** SQLite write transactions so the UI remains responsive at 60 fps. Bundle fonts, outline icons, OCR models, and `receipt_hybrid_v2.onnx` directly inside the app package for 100% offline airplane-mode operation.

### 3.1 Development directory

Create the standalone Flutter mobile project under `pocketledger_mobile/` (keeping offline Python ML training scripts in `ml/` and historical experiments in `project_versions/` as archived evidence). The following is the target directory layout for implementation.

```text
pocketledger_mobile/
├── pubspec.yaml                       # Flutter deps, local fonts, bundled asset declarations
├── assets/
│   ├── models/
│   │   ├── receipt_hybrid_v2.onnx     # Fine-tuned row classifier & total reranker (~103.7 KB)
│   │   └── calibration_v2.json        # Temperature scaling parameters (T_row, T_cand)
│   └── icons/                         # Local outline icon assets
├── migrations/
│   └── 001_initial_schema.sql         # Five-table SQLite ERD + idempotency columns
├── lib/
│   ├── main.dart                      # App bootstrap, DB migration, bundled model init
│   ├── app/
│   │   ├── theme.dart                 # Material 3 ColorScheme, ThemeExtension, M3 curves
│   │   └── router.dart                # Adaptive NavigationBar / NavigationRail routes
│   ├── domain/
│   │   ├── models/                    # Immutable DTOs (int *_sen fields, DraftReceipt, etc.)
│   │   ├── calendar_rules.dart        # Pure Dart UTC 14-week math & sen splitting
│   │   ├── deduplication.dart         # NFKC normalization, SHA-256 fingerprint rules
│   │   └── money.dart                 # Exact fixed-point string-to-sen parser & RM formatter
│   ├── application/
│   │   ├── receipt_scanner_service.dart
│   │   ├── expense_ledger_service.dart
│   │   ├── funding_service.dart
│   │   ├── budget_service.dart
│   │   └── semester_service.dart
│   ├── data/
│   │   ├── database_helper.dart       # sqflite singleton, foreign keys, migrations
│   │   ├── receipt_storage.dart       # App-private UUID file persistence & previews
│   │   └── ocr/
│   │       ├── receipt_extractor.dart # Pluggable ReceiptExtractor interface (M0/M1/M2)
│   │       ├── isolate_pipeline.dart  # Background Isolate decoding & preprocessing
│   │       ├── hybrid_onnx_extractor.dart # Offline OCR boxes + ONNX Runtime Mobile M2
│   │       └── rule_fallback_parser.dart  # Deterministic Dart M0 fallback parser
│   ├── features/
│   │   ├── home/                      # Balance hero, Spending Donut, Recent list
│   │   ├── scan/                      # Camera, gallery, PDF picker & stage chip
│   │   ├── review/                    # Editable draft & InteractiveViewer comparison
│   │   ├── expenses/                  # Persistent ScrollController filter strips & edit
│   │   ├── funding/                   # Pending/Received list & Mark received sheet
│   │   └── budget/                    # 14-week strip, category limit cards, rollover
│   └── widgets/                       # Shared SpendingDonut, CategoryBadge, BottomSheets
├── test/                              # Dart unit, SQLite FFI & widget tests
├── integration_test/                  # On-device Android airplane-mode tests (F1–F24)
└── README.md                          # Build, APK install and offline demo guide
```

Offline Python training, dataset hygiene, calibration, and ONNX export live separately in `ml/` (never packaged into the APK). Keep local build artifacts, signing keys, and personal receipt images outside source control. Existing shared test images live in `assets/receipt_images`.

## 4. Feature 1 — AI receipt scanner

### 4.1 Input and document handling

The scan screen accepts live phone camera capture (`camera` / `image_picker`), gallery JPG/JPEG/PNG import, and local PDF selection (`file_picker`). When camera permission is denied, keep gallery, PDF picker, and manual entry immediately accessible. Before launching the background `Isolate`, `ReceiptScannerService` validates size, supported format, and decodability.

- Use the original file bytes for SHA-256 before any transformation.
- Use a generated UUID receipt ID and managed path under app-private storage (`getApplicationDocumentsDirectory()/receipts/`). The original filename is metadata only.
- Validate actual content with an image or PDF decoder. Handle corrupt, encrypted or unsupported documents with a clear plain-language message.
- Keep the 16 MiB file limit, 25-megapixel decoded-image cap and up to five PDF pages. Validate limits before allocating large pixel buffers and tune them on the target Android phone.
- Use a local on-device PDF renderer (`pdfrx` or `pdfx`, subject to license check during setup) to rasterize pages at approximately 200 DPI inside the pixel cap. Process pages in order and identify each OCR box by page index.
- For multipage documents representing one receipt, combine pages in reading order and check the final summary. If multiple unrelated receipts appear in one PDF, ask the student to import individual documents for separate expenses.
- Store the original locally and generate scaled preview images for `InteractiveViewer`. Apply EXIF orientation normalization before preprocessing.

An exact file already attached to a confirmed transaction can immediately return the existing expense ID. An unconfirmed file can resume its draft, which avoids repeated OCR work.

### 4.2 OpenCV preprocessing

Reuse the tested logic in `prepare_with_stages()` before restructuring it. The current pipeline scales the grayscale image to a maximum side of 1,200 pixels for sharpness measurement, detects contours with Canny edges, checks candidate quadrilaterals, and applies a perspective transformation only when a suitable boundary is identified.

1. Decode and orient the image. Preserve the original for human comparison.
2. Calculate the variance of the Laplacian on the scaled grayscale image.

   `sharpness = Variance(Laplacian(gray))`

   The existing threshold is 60. Treat it as a configurable warning. Calibrate it using clear and blurred samples of different sizes because thermal print and camera resolution affect the score.

3. Detect receipt boundaries with Gaussian smoothing, Canny edges and contour approximation.
4. Accept four-corner perspective correction only when the contour is sufficiently large, convex and geometrically reasonable. Preserve an uncropped version and show the transformed preview.
5. Apply the existing soft CLAHE enhancement. The RapidOCR v2 implementation uses clip limit 1.5, an 8 by 8 grid and a 50:50 blend with ordinary grayscale.
6. Run OCR on the selected enhanced image. If extraction is missing important fields, optionally retry on the original grayscale image or a targeted high-resolution crop around the total. Limit retry work and retain both candidates for comparison.

The image stages should emit original, enhanced and optional dewarped previews, sharpness value and preprocessing warnings. The earlier experiments show that aggressive sharpening and binary thresholding can amplify thermal-paper noise. Test enhancement against real receipt ground truth.

### 4.3 On-device offline OCR and bundled ONNX extractor

Wrap extraction behind a pluggable Dart `ReceiptExtractor` interface running inside the background `Isolate`, reusing a lazily initialized engine instance and serializing concurrent scans to bound mobile memory:

- **`M2` (Recommended FYP1 default — Hybrid ONNX):** Stage 1 extracts offline text regions, polygons, and confidences on-device using either bundled offline Latin `google_mlkit_text_recognition` v2 or bundled `PP-OCR` ONNX Runtime Mobile models. Stage 2 runs the fine-tuned `assets/models/receipt_hybrid_v2.onnx` (`103.7 KB` Row-Role Classifier + Candidate `total_sen` Reranker) and `assets/models/calibration_v2.json` via `onnxruntime` / `flutter_onnxruntime` (`< 5 ms` inference).
- **`M0` (Deterministic fallback):** Pure Dart spatial/regex layout parser over the same OCR boxes when ONNX model loading fails or during isolated unit tests.
- **`M1` (Research candidate):** Compact end-to-end VLM (`Florence-2-base` / `Donut-base` ONNX INT8) evaluated offline in `ml/` for future selective fallback if device RAM and latency permit.

Bundle all model files directly inside Flutter `assets/models/` (never downloaded at runtime). Fail cleanly with `OcrUnavailableException` and a direct manual-entry path if an asset is missing. Verify inference in airplane mode with zero network access, and record model identifiers, plugin versions, and device specs alongside benchmark results.

Normalize the OCR results into an internal structure containing:

```json
{
  "page": 1,
  "text": "TOTAL RM 28.50",
  "polygon": [[30, 620], [410, 620], [410, 645], [30, 645]],
  "confidence": 0.96
}
```

The polygon and confidence values here are illustrative. Retain them from the actual OCR result. Confidence is evidence about model recognition and requires calibration against real examples.

### 4.4 Spatial receipt parsing

OCR converts visual text into recognized strings and coordinates. The receipt parser interprets business fields and identifies which numbers represent transaction values.

Existing `rows_from_boxes()` estimates token positions within OCR phrases, groups text into horizontal rows using vertical centers and sorts words by horizontal coordinate. Keep the original polygons as well, since estimated word coordinates are approximate.

Reuse the current parser's header/body/summary/footer logic and numbered item table recovery. Extend it incrementally using ground-truth examples.

| Receipt zone | Fields and parsing technique |
| --- | --- |
| Header | Merchant, address, registration number, invoice/reference ID, date and optional time. Prefer labelled tokens and likely header rows. |
| Item body | Product description, SKU/barcode, quantity, unit price and line total. Pair text-only description rows with subsequent aligned numeric rows. |
| Summary | Subtotal, document discount, tax, service charge, rounding and total. Recognize English/Malay labels and separate monetary totals from item counts. |
| Payment/footer | Cash paid, change and payment reference when printed. Preserve these for verification. |

Test supermarket receipts with two-line items and promo discounts, numbered restaurant tables, bookstore receipts, long thermal slips and fuel receipts. Mark fuel-specific litres/unit price extraction as a parser extension after the general workflow is stable. A manual total remains possible when item detail cannot be reliably recovered.

Missing fields remain null. Label quantities and unit prices inferred from other values as derived. Preserve original recognized strings. Avoid auto-correcting product or monetary values without evidence and student review.

### 4.5 Receipt data contract

The existing JSON uses `header`, `items`, `summary`, `audit` and `raw_rows`. Retain those concepts and add a versioned draft contract with explicit units. The scanner returns a candidate receipt with fields and evidence. The final expense is a separate confirmed database record.

Example, based on the structure of the existing sample output:

```json
{
  "schema_version": 1,
  "receipt_id": "generated-local-id",
  "status": "draft",
  "header": {
    "company_name": "RR REZEKI REJAB ENTERPRISE",
    "invoice_id": "2-8055",
    "date": "2026-10-08",
    "time": "17:24:00",
    "address": null
  },
  "currency": "MYR",
  "items": [
    {"description": "FRIED CHICKEN 5 PCS", "quantity": "1", "unit_price_sen": 2350, "line_total_sen": 2350},
    {"description": "ORIGINAL FRIED CHICKEN", "quantity": "1", "unit_price_sen": 500, "line_total_sen": 500}
  ],
  "summary": {
    "subtotal_sen": 2850,
    "discount_sen": 0,
    "tax_sen": 0,
    "service_sen": 0,
    "rounding_sen": 0,
    "total_sen": 2850,
    "cash_paid_sen": 5000,
    "change_sen": 2150
  },
  "audit": {
    "math_passed": true,
    "flags": ["blur"],
    "review_required": true
  },
  "field_evidence": {}
}
```

This example illustrates the target contract, not a new OCR benchmark. In the implementation, evidence maps each field to the original text region, page, recognition confidence and any derivation. Keep raw OCR output separate from the corrected values.

### 4.6 Monetary audit

Use 64-bit Dart `int` sen (`100 sen = RM1`) for all accounting fields. Parse money strings at the form/extractor boundary using an exact fixed-point string-to-sen parser (never IEEE-754 `double` multiplication); reject malformed, excessive precision or negative expense totals. Signed discount and rounding values remain valid adjustments. Quantity can be fractional for weighed items and is represented separately.

The audit checks:

```text
items_sum_sen   = sum(net line totals)
expected_total  = items_sum_sen + document_discount_sen
                  + tax_sen + service_sen + rounding_sen

subtotal_check  = printed subtotal compared with the appropriate item basis
total_check     = expected_total == printed total
cash_check      = cash_paid_sen - change_sen == total_sen (cash payment)
```

Use a signed document discount, and include each adjustment once. For inclusive-tax receipts, printed tax may be informational and already included in the line totals. Identify whether tax is included before adding it. Reconcile line quantities with prices when both are printed, including applicable item-level discounts, rounding and fractional quantities.

The audit returns specific flags for missing merchant/date/total, mismatch, low OCR confidence, low sharpness, ambiguous amount, truncated image and other relevant uncertainty. The existing 0.65 region and 0.8 aggregate confidence thresholds are starting points for calibration. An arithmetic pass and a high model score still require human confirmation.

### 4.7 Receipt AI fine-tuning path (v4 → v5 mobile bundle)

To improve generalization to unseen Malaysian thermal receipts within offline mobile constraints, the Python training pipeline (`ml/`, executed offline on GPU/desktop) trains on [amohseni/receipt_VLM_information_extraction](https://huggingface.co/datasets/amohseni/receipt_VLM_information_extraction) (`870` train / `97` test Malaysian receipts, merchant-disjoint split `train_ft` / `val_ft` / frozen `hf_test`, plus `19` unique local campus receipts as `campus_ood`). Track A evaluates compact VLMs (`Florence-2-base` / `Donut-base` ONNX INT8, with `Qwen2.5-VL-3B-Instruct` QLoRA as an offline teacher benchmark). Track B — the recommended FYP1 mobile path (`M2`) — exports a compact **`assets/models/receipt_hybrid_v2.onnx` (`103.7 KB`)** row-role classifier and candidate `total_sen` reranker plus `calibration_v2.json` directly into Flutter for on-device ONNX Runtime Mobile inference behind the pluggable `ReceiptExtractor` interface, emitting the unchanged `schema_version = 1` draft JSON for mandatory human Review. See [fine-tuning plan](07_ai_pipeline/vlm_finetuning_plan.md).

## 5. Feature 2 — Editable Digital Receipt and manual entry

The report's Activity and Sequence diagrams (pp. 24–25) establish the intended order of extraction, user correction, duplicate analysis, transaction commit and dashboard refresh.

```mermaid
sequenceDiagram
    actor Student
    participant UI as Flutter UI
    participant ISO as ScannerIsolate
    participant SVC as ExpenseLedgerService
    participant DB as SQLite (sqflite)
    Student->>UI: Capture camera / pick JPG, PNG or PDF
    UI->>ISO: scanReceipt(filePath)
    ISO-->>UI: Draft JSON, evidence and audit
    ISO->>DB: Save draft and SHA-256 hash
    UI-->>Student: Open editable Receipt Review
    Student->>UI: Review and correct fields
    UI->>SVC: confirmReceipt(receiptId, requestId, reviewedFields)
    SVC->>DB: Validate duplicate keys and commit transaction
    alt Duplicate
        SVC-->>UI: DuplicateConflictException (existing tx)
    else Unique, valid expense
        SVC-->>UI: SavedTransaction result
        UI->>SVC: loadHomeDashboard(semesterId)
        SVC-->>UI: Recalculated budget and donut slices
    end
```

The review page should display the original receipt or PDF page with zoom, a form for merchant/date/reference/category/total, editable items and adjustments, and nearby warning messages. Allow add/remove item rows and an explicit total-only expense mode when the original document lacks an itemized breakdown or its detail is unreadable.

The user verifies the amount and category before clicking Save Expense. Recalculate audit results when numbers change and again on the server. Required confirmed fields are the semester, category, merchant/description, transaction date and positive total. The invoice ID and address may be absent. For an incomplete itemization, show that detail is incomplete and record that the student manually verified the printed total. For a complete itemization, the user should correct inconsistent numeric values or explicitly record a reviewed discrepancy and reason.

A manual entry form serves purchases such as campus food stalls that accept QR payment but issue no paper receipt. It records merchant or description, amount, date, category and an optional note/reference. It enters the same validated expense workflow and receives the same transaction duplicate check.

### 5.1 Draft lifecycle

| State | Behaviour |
| --- | --- |
| Draft | Original file and OCR result have been stored for review. No expense exists yet. |
| Confirmed | A validated expense has been committed and linked to the document. |
| Discarded | A user-cancelled draft may be removed after checking that its file is unreferenced. |

If OCR fails, keep the document available for manual correction, offer retry and display the extraction error. If the student switches apps, rotates the phone, or OS memory pressure closes the app during review, persist and reopen the saved draft on resume. A repeated confirm request for the same already-confirmed receipt returns the existing transaction result. Store corrected values separately from raw OCR evidence.

### 5.2 Edit a confirmed purchase

Allow corrections within an open term. Display the old and new values and the predicted change in recorded balance. Verify date, category, line amounts and duplicate candidates, excluding this transaction. Require the current revision. Update the same transaction and reviewed receipt together, retaining the original image and raw OCR. Invalidate the old and new weekly and category summaries. Handle repeated requests once. See [persistence details](06_system_architecture/database_design.md).

## 6. Feature 3 — Duplicate detection

The existing transaction fingerprint is a good baseline. We will extend it because the report explicitly requires both file and transaction hashes.

| Evidence | Construction | Handling |
| --- | --- | --- |
| Exact file | SHA-256 of original file bytes | Block second expense from the exact confirmed document. Resume an existing draft. |
| Invoice | Normalized merchant identity plus normalized invoice/reference ID | Flag a potential match and show the existing expense. Different merchants may use the same invoice numbers. |
| Transaction | SHA-256 of versioned canonical merchant, ISO date, integer sen and currency | Flag matching transactions across scanned and manual entry, even when a receipt is photographed again. |

Use Unicode normalization, case folding and whitespace normalization for merchant comparison. Preserve the human-readable merchant name. Avoid stripping meaningful identity characters indiscriminately. Normalize a confirmed date to YYYY-MM-DD and serialize fingerprints as a canonical JSON array before hashing.

```dart
import 'dart:convert';
import 'package:crypto/crypto.dart';
import 'package:unorm_dart/unorm_dart.dart' as unorm;

String normalizeMerchant(String merchant) {
  final nfkc = unorm.nfkc(merchant).toLowerCase();
  return nfkc.trim().replaceAll(RegExp(r'\s+'), ' ');
}

String transactionHash({
  required String merchant,
  required String dateIso,
  required int amountSen,
  String currency = 'MYR',
}) {
  final payload = ['v1', normalizeMerchant(merchant), dateIso, amountSen, currency];
  final bytes = utf8.encode(jsonEncode(payload));
  return sha256.convert(bytes).toString();
}
```

Compute final keys from corrected fields at save time. File hashes are stable for identical bytes. Re-encoding, cropping or taking a new photo changes the file hash, so the business fingerprint identifies additional possible duplicates.

Two legitimate meals at the same merchant on the same date can cost the same amount. Treat an equal merchant/date/amount hash as a possible duplicate, display the recorded expense and block ordinary confirmation. Where a student can verify distinct purchases using different printed references or a trustworthy time, provide a deliberate resolution action that records the distinguishing information and review reason. Exact duplicate documents remain blocked. Unknown invoice IDs and dates never become placeholder hashes.

All confirmation checks and database writes occur inside one SQLite write transaction using `BEGIN IMMEDIATE`. Query matching keys, validate any resolution, insert the expense, link the receipt and commit together. A unique receipt association and unique request ID prevent double-click or retry duplication. Map integrity errors to a useful duplicate response. Returning success only after commit prevents accidental count changes on failed writes.

## 7. Database design

The five core entities come from the report's ERD (Figure 6, p. 27). Use integer sen in place of the illustrative float columns to preserve exact cent-level arithmetic. Add lifecycle, audit and idempotency attributes to support the reviewed workflow. The line-item array can initially live in confirmed receipt JSON because categorization and budgeting are transaction-level for FYP1. FYP2 can normalize line items into a child table if item-level analysis becomes necessary.

```mermaid
erDiagram
    SEMESTER ||--o{ FUNDING_AID : includes
    SEMESTER ||--o{ BUDGET_CATEGORY : defines
    SEMESTER ||--o{ EXPENSE_TRANSACTION : records
    BUDGET_CATEGORY ||--o{ EXPENSE_TRANSACTION : classifies
    RECEIPT_DOCUMENT o|--o| EXPENSE_TRANSACTION : supports
```

### 7.1 Proposed initial SQL migration

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE semester (
    semester_id INTEGER PRIMARY KEY,
    semester_name TEXT NOT NULL,
    start_date TEXT NOT NULL,
    end_date TEXT NOT NULL,
    duration_weeks INTEGER NOT NULL DEFAULT 14 CHECK(duration_weeks = 14),
    rollover_sen INTEGER NOT NULL DEFAULT 0 CHECK(rollover_sen >= 0),
    previous_semester_id INTEGER UNIQUE REFERENCES semester(semester_id),
    status TEXT NOT NULL DEFAULT 'open' CHECK(status IN ('open','closed')),
    CHECK(date(start_date) IS NOT NULL AND date(end_date) IS NOT NULL),
    CHECK(end_date = date(start_date, '+97 days'))
);

CREATE TABLE funding_aid (
    funding_id INTEGER PRIMARY KEY,
    semester_id INTEGER NOT NULL REFERENCES semester(semester_id),
    source_type TEXT NOT NULL,
    source_name TEXT NOT NULL,
    amount_sen INTEGER NOT NULL CHECK(amount_sen > 0),
    status TEXT NOT NULL CHECK(status IN ('pending','received')),
    expected_date TEXT,
    received_date TEXT,
    memo TEXT,
    CHECK(
        (status = 'pending' AND received_date IS NULL)
        OR (status = 'received' AND received_date IS NOT NULL)
    )
);

CREATE TABLE budget_category (
    category_id INTEGER PRIMARY KEY,
    semester_id INTEGER NOT NULL REFERENCES semester(semester_id),
    category_name TEXT NOT NULL,
    planned_sen INTEGER NOT NULL CHECK(planned_sen >= 0),
    UNIQUE(semester_id, category_name),
    UNIQUE(semester_id, category_id)
);

CREATE TABLE receipt_document (
    receipt_id INTEGER PRIMARY KEY,
    file_path TEXT NOT NULL,
    original_filename TEXT NOT NULL,
    media_type TEXT NOT NULL,
    file_hash TEXT NOT NULL UNIQUE,
    raw_ocr_json TEXT,
    draft_json TEXT,
    confirmed_json TEXT,
    confidence_flag INTEGER NOT NULL DEFAULT 1 CHECK(confidence_flag IN (0,1)),
    status TEXT NOT NULL DEFAULT 'draft' CHECK(status IN ('draft','confirmed')),
    uploaded_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE expense_transaction (
    transaction_id INTEGER PRIMARY KEY,
    revision INTEGER NOT NULL DEFAULT 1 CHECK(revision >= 1),
    semester_id INTEGER NOT NULL REFERENCES semester(semester_id),
    category_id INTEGER NOT NULL,
    receipt_id INTEGER UNIQUE REFERENCES receipt_document(receipt_id),
    merchant_name TEXT NOT NULL,
    transaction_date TEXT NOT NULL,
    transaction_time TEXT,
    invoice_id TEXT,
    invoice_key TEXT,
    total_sen INTEGER NOT NULL CHECK(total_sen > 0),
    currency TEXT NOT NULL DEFAULT 'MYR' CHECK(currency = 'MYR'),
    entry_source TEXT NOT NULL CHECK(entry_source IN ('scan','manual')),
    duplicate_hash TEXT NOT NULL,
    confirmed_identity TEXT NOT NULL UNIQUE,
    duplicate_resolution_reason TEXT,
    request_id TEXT NOT NULL UNIQUE,
    memo TEXT,
    created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (semester_id, category_id)
        REFERENCES budget_category(semester_id, category_id),
    CHECK(entry_source = 'manual' OR receipt_id IS NOT NULL)
);

CREATE INDEX idx_expense_date ON expense_transaction(semester_id, transaction_date);
CREATE INDEX idx_expense_category ON expense_transaction(semester_id, category_id);
CREATE INDEX idx_expense_hash ON expense_transaction(duplicate_hash);
CREATE INDEX idx_expense_invoice ON expense_transaction(invoice_key);
CREATE INDEX idx_funding_status ON funding_aid(semester_id, status, received_date);
```

The proposed SQL declares the core relational constraints. Application validation also checks canonical date formats, nonblank text, allowed funding sources, semester boundaries, no overlapping semesters, valid received dates and coherent receipt states. Use a write transaction to enforce semantic constraints across tables. For normal confirmation, `confirmed_identity` is the basic transaction fingerprint. For a reviewed distinct purchase, it is a hash of the candidate fingerprint plus validated distinct reference/time information. The duplicate lookup still uses `duplicate_hash` and `invoice_key` so a previously resolved collision remains discoverable. Completed draft links and request IDs enforce safe retries.

Store private receipt files under the application data directory using generated paths. Write via a temporary file and atomic rename; if database insertion fails, remove or reconcile orphaned files. Restrict file-serving routes to database-owned paths. Periodically identify unreferenced files. Backups include the database and its receipt files using a consistent SQLite backup operation. Document restoring the same storage layout.

The existing staging database has three rows at inspection. Keep it as a historical artifact. If old scans are needed in the integrated system, import them as unconfirmed drafts after checking their available metadata. Source documents may be unavailable. No historical staging scan should increase spending without student confirmation.

## 8. Feature 4 — Student Funding Aid Tracker

Create semester-specific funding records for PTPTN, scholarship, zakat, family allowance, part-time wages and other permitted sources.

A funding entry has an expected amount, source, status, expected date and optional memo. The user can mark it received and provide the actual amount and receipt date. If expected and actual amounts differ, record the actual disbursement and preserve the outstanding amount as a separate pending entry where applicable.

Use a single database transaction to split a partial payment.

- Initial PTPTN expected amount RM2,000 creates one pending record.
- RM1,500 is received. Update the received portion to RM1,500 and create a remaining pending portion of RM500.
- When RM500 arrives, mark the pending portion received.
- The received balance increases by RM1,500 and then RM500 exactly once.

For a full receipt, update the existing pending row with `WHERE status = 'pending'` and verify the affected row count. Prevent repeat requests from creating new received rows. For separately logged disbursements, use stable request IDs or a database uniqueness mechanism during creation. Provide a clear history of funding entries and their payment dates.

The dashboard uses two distinct values.

```text
received_aid = SUM(amount_sen WHERE status = 'received'
                   AND received_date <= report_as_of_date)

pending_aid  = SUM(amount_sen WHERE status = 'pending')
```

Expected aid can be shown as an upcoming funding timeline. The available balance includes received funding only. Correcting received funding recalculates the balance immediately. Loan administration and outstanding PTPTN liability tracking belong to later project scope.

## 9. Feature 5 — Smart Semester Budget

### 9.1 Semester setup and rules

One semester covers 14 consecutive weeks (98 calendar days), starting on the student's selected date. Its inclusive end date is start date plus 97 days. Weekends, holidays and breaks count normally. Display each budget week with dates, independently of teaching weeks. Use Malaysian local calendar dates for transaction and funding records. Store audit timestamps in UTC or another explicit consistent timezone.

The setup screen creates category allocations for student expenses such as food, transportation, academic materials, accommodation, mobile data and other spending. Students may edit category names and planned amounts. Use full-semester category allocations as the base plan and derive a simple equal weekly allocation for FYP1.

Assign each expense to exactly one semester based on the transaction date and selected semester. Reject out-of-period dates or ask the user to select the appropriate semester.

```text
week_number = floor((transaction_date - semester_start_date).days / 7) + 1
valid range = 1 through 14
```

Week 1 covers days 0–6. Week 14 covers days 91–97. Compute elapsed whole days in Dart using `DateTime.utc(year, month, day)` difference so timezone or daylight offsets never shift a boundary day. Reports for historical semesters should use their own date range.

```dart
int budgetWeekForDate(DateTime txDate, DateTime semesterStart) {
  final txUtc = DateTime.utc(txDate.year, txDate.month, txDate.day);
  final startUtc = DateTime.utc(
    semesterStart.year,
    semesterStart.month,
    semesterStart.day,
  );
  final days = txUtc.difference(startUtc).inDays;
  if (days < 0 || days > 97) {
    throw ArgumentError('Date outside the 14-week semester (days 0..97)');
  }
  return (days ~/ 7) + 1;
}
```

### 9.2 Budget calculations

All amounts are integers in sen throughout the calculation. Compute data from committed transactions and received funding, rather than maintaining a second mutable running balance.

```text
available_funds     = rollover_sen + received_aid_sen - actual_expenses_sen
category_remaining  = planned_category_sen - category_actual_sen
planned_total       = sum(category_planned_sen)
budget_remaining    = planned_total - actual_expenses_sen
expected_aid        = sum(pending aid)
weekly_actual       = sum(expenses assigned to that week)
```

Use an as-of date for balance and actual spending snapshots and include only transactions dated on or before it. Show planned allocations as independent from current available funds. Students may allocate more than currently received, in anticipation of later aid. Highlight this difference in the dashboard. Show negative results explicitly when spending exceeds received funds or a category's plan.

Even division of a category allocation across 14 weeks can produce fractional sen. Use integer division, distributing the remainder one sen at a time over the earliest weeks, so weekly plan values add exactly to the category total.

```dart
List<int> splitAllocationAcrossWeeks(int plannedSen, {int weeks = 14}) {
  final quotient = plannedSen ~/ weeks;
  final remainder = plannedSen % weeks;
  return List<int>.generate(
    weeks,
    (index) => quotient + (index < remainder ? 1 : 0),
  );
}
```

For the 14-week chart, group actual expenses by week and category, then plot planned and actual values. Future weeks can show planned amounts. The current weekly budget remaining is its planned allocation minus spending recorded for that week. Predictive safe-to-spend and financial runway are FYP2 features.

### 9.3 Worked example

Assume semester rollover RM100, received scholarship RM1,200, pending PTPTN RM2,000 and confirmed expenses RM350.

| Metric | Calculation | Result |
| --- | --- | ---: |
| Available funds | RM100 + RM1,200 - RM350 | RM950 |
| Pending aid | PTPTN awaiting disbursement | RM2,000 |
| Semester planned budget | Sum of category allocations | RM1,400 |
| Budget remaining | RM1,400 - RM350 | RM1,050 |
| Food category remaining | RM700 planned - RM200 actual | RM500 |
| Weekly food allocation | RM700 / 14 weeks | RM50 |

The available cash (RM950) and remaining category plan (RM1,050 total) answer different questions. After the RM2,000 aid is actually received, the available funds become RM2,950 with other values unchanged.

### 9.4 Semester rollover

Closing a semester is an explicit action. Recalculate final available funds from all confirmed in-period expenses and received funding. If funds are positive, transfer that amount as the next semester's opening rollover. Create the next semester and close the source semester in one transaction. The unique previous-semester relationship prevents applying the same rollover twice.

Negative funds should be displayed as an unresolved shortfall for review. Carryover of debt is outside the initial cash-rollover rule. Pending aid is shown separately and may be reassigned to the next semester through a controlled user action if it was never received. Preserve history. Protect closed semesters against edits that would invalidate an already-committed rollover, or implement an explicit correction/reopening procedure that recalculates downstream rollover before allowing changes.

## 10. Flutter navigation and local service contracts

Use Material 3 navigation (`NavigationBar` on phones `< 840 dp`, `NavigationRail` on expanded tablets `>= 840 dp`) with `go_router` routes and direct typed calls into local Dart application services — zero local HTTP server or CSRF layer needed.

| Route / Screen | Local Dart service call | Purpose |
| --- | --- | --- |
| `/home` (Home) | `BudgetService.loadDashboard(semesterId)` | Balance hero, Spending Donut slices, remaining plan bar and recent list |
| `/semesters` (Setup) | `SemesterService.createSemester(request)` | List or create a 14-week semester |
| `/semesters/:id/categories` | `SemesterService.saveCategories(semesterId, items)` | View and edit category allocations |
| `/expenses/:id/edit` | `ExpenseLedgerService.editExpense(request)` | Save a reviewed correction with revision check in an open term |
| `/semesters/:id/close` | `SemesterService.closeSemester(request)` | Preview and apply rollover to a new semester |
| `/scan` (Scan sheet / screen) | `ReceiptScannerService.scanFile(filePath)` | Validate file, check SHA-256 hash, run background `Isolate` OCR/ONNX and persist draft |
| `/review/:receiptId` | `ExpenseLedgerService.confirmReceipt(request)` | Open editable draft, verify duplicates and commit expense atomically |
| `/review/:receiptId` (Discard) | `ReceiptScannerService.discardDraft(receiptId)` | Discard unconfirmed draft and clean unreferenced file |
| `/manual` (Manual entry) | `ExpenseLedgerService.createManualExpense(request)` | Save dated, categorized expense without attachment |
| `/expenses` (Expenses) | `ExpenseLedgerService.queryExpenses(filter)` | Confirmed ledger with in-place persistent `ScrollController` week/category strips |
| `/funding` (Funding) | `FundingService.createFunding(request)` | List or create pending/received aid |
| `/funding` (`Mark received` sheet) | `FundingService.receivePayment(request)` | Full or partial disbursement inside one SQLite transaction |

Return typed result DTOs or structured domain exceptions (`ValidationException`, `DuplicateConflictException`, `StaleRevisionException`, `OversizeDocumentException`, `OcrUnavailableException`). Attach per-field messages so forms keep entered text and move focus straight to the affected input. Render recognized receipt text via ordinary Flutter `Text` widgets (never unescaped HTML/WebView). Keep internal filesystem paths inside the data layer.

Query expenses per category and funding totals in separate SQLite queries (or pre-aggregated CTEs) to avoid cross-join row multiplication between `expense_transaction` and `funding_aid`. Package all fonts, icons, and ML assets inside the APK for 100% offline use.

## 11. Implementation order and responsibilities

The report's Appendix B (pp. 31–32) divides responsibilities equally. Ameer owns the main Flutter screens, Spending Donut, funding and budget integration. Tengku owns technical architecture, `sqflite` schema integration, on-device OCR/ONNX pipeline, duplicate detection and system testing. Both review the shared Dart service contracts and integration tests.

| Milestone | Work and output | Lead |
| --- | --- | --- |
| M1 — Establish baseline | New `pocketledger_mobile/` Flutter project, bundled `assets/models/receipt_hybrid_v2.onnx`, preserved fixtures, offline Android build startup | Tengku |
| M2 — Schema and semester foundation | Five-table `sqflite` migration, pure Dart `int` sen/calendar rules, semester/category setup | Both |
| M3 — Scanner and draft review | Background `Isolate` preprocessing, PDF rasterization, offline OCR + `M2` ONNX extractor, `InteractiveViewer` Review screen, manual entry | Tengku (pipeline), Ameer (review UI) |
| M4 — Confirmed expense ledger | Final-field deduplication, atomic confirmation, persistent-strip `Expenses` list, edit & duplicate sheets | Tengku |
| M5 — Funding and budget | Pending/received aid, atomic partial receipt, Spending Donut, 14-week strip, category limits and rollover | Ameer |
| M6 — Integrated verification | On-device `M2` accuracy/latency/RAM benchmarks, duplicate/concurrency tests, airplane-mode `F1–F24` runs | Both |
| M7 — Demo and report | Final phone screenshots, benchmark tables, updated architecture diagrams, APK install guide and supervisor demo | Both |

The report lists Weeks 11–13 for development, seminar Week 12 on 21–25 December 2026 and report submission on 14 January 2027. Prioritize a working end-to-end airplane-mode mobile slice first: create a semester, log aid, scan one receipt on-device, edit and confirm, block its duplicate, and show the Spending Donut and balance update.

### 11.1 Flutter environment and offline APK workflow

Build and test the standalone mobile app using the Flutter SDK and Android toolchain (with `ml/` Python training run separately only when retraining ONNX weights):

```bash
cd pocketledger_mobile
flutter pub get
flutter test
flutter build apk --release
flutter install
```

Initial `flutter pub get` and SDK setup require internet access; once built and installed with bundled `assets/models/`, the Android APK operates 100% offline in airplane mode. Validate `integration_test/` on a physical Android phone or emulator (`flutter test integration_test`).

## 12. Testing, evaluation and acceptance criteria

The existing receipt set contains 20 input photos and 20 result/reference images. Establish manually verified labels from the original inputs, grouping visually duplicated or related captures so they cannot inflate accuracy metrics. Keep a fixed regression set and separate held-out receipts for generalization. Anonymize any personal information in academic evidence.

### 12.1 Functional acceptance tests

**FYP1 covers all 24 cases (`F1–F24`)** directly on the standalone Flutter mobile application, including physical-phone airplane-mode verification (`F18`, `F23`) and adaptive/lifecycle resilience (`F24`).

| Test | Action | Expected result |
| --- | --- | --- |
| F1 | Import a clear JPG/PNG | Merchant/date/items/total appear in draft with previews. Available funds unchanged before confirm. |
| F2 | Import a supported PDF | On-device rasterization and extraction produce an editable draft for the receipt. |
| F3 | Import malformed/oversized input | Useful error, no confirmed expense, no corrupted database record. |
| F4 | Import faded or blurred receipt | Plain-language warnings (`Photo looks blurry`), editable fields and manual fallback remain available. |
| F5 | Correct total/date and select category | Confirmed values, recalculated audit and hashes reflect edits. |
| F6 | Re-import identical file | Existing confirmed transaction shown. No new expense. |
| F7 | Photograph or re-encode same receipt | Business key detects matching candidate. |
| F8 | Same date/merchant/amount, distinct purchases | Warning and deliberate distinct-reference resolution when justified. |
| F9 | Double-tap save or retry after interruption | One confirmed expense and one receipt linkage. |
| F10 | Add RM500 pending aid | Pending amount increases, available balance remains unchanged. |
| F11 | Mark aid received twice | Available balance increases by RM500 once. |
| F12 | Receive partial aid | Received and pending portions sum to the original expected amount. |
| F13 | Record expenditure on first/last calendar day | Correct week 1 or week 14; dates outside semester rejected. |
| F14 | Record manual expense | Category and semester totals update through the same business logic. |
| F15 | Spend above category/funds | Actual value and negative remaining amount shown accurately. |
| F16 | Close semester with positive remaining funds | Rollover transferred once, source history retained. |
| F17 | Force-close and relaunch Flutter app | Confirmed expenses, drafts, funding and budgets persist in SQLite. |
| F18 | Cold-start the installed Flutter app in airplane mode | Bundled UI, OCR/ONNX assets and SQLite operate locally with zero network access. |
| F19 | Log a purchase during a holiday | It counts in the dated budget week. |
| F20 | Correct an expense and retry | One transaction with the corrected value and balance. |
| F21 | Change week and category | Only the intended summaries change. Conflicting or closed edits are rejected. |
| F22 | Check repeats during creation and editing | Exact copies are blocked. Verified distinct purchases are counted once each. |
| F23 | FYP1 · Physical phone in airplane mode with the laptop off | All five journeys work standalone on the smartphone. Saved data and receipt originals persist after relaunch. |
| F24 | FYP1 · Adaptive layout & lifecycle resilience | Verify `360 dp` phone, `>= 600 dp` split-screen/tablet, `200%` text scaling, camera permission denial fallback, and backgrounding/resuming mid-review preserving draft edits. |

Add tests for transaction rollback after a failed insert, invalid receipt links, cross-semester category IDs, malformed monetary text, malformed dates, same invoice from different merchants and backup/restore.

### 12.2 OCR and ML extraction evaluation

Record raw extraction accuracy before user correction separately from post-review confirmed accuracy, scored offline on frozen `hf_test (n=97)`, `campus_ood (n=19 unique)`, and `synthetic_suite (n=9)` plus **on-device Android runtime timing/memory checks**. Full equations (`TP`/`FP`/`FN`/`TN`, Precision, Recall, F1, Macro/Micro-F1, Exact-Match Accuracy, ANLS, CER, and ECE) and target promotion gates are specified in the [evaluation protocol](07_ai_pipeline/evaluation_metrics.md).

| Metric | Measurement |
| --- | --- |
| Field Precision, Recall & F1 | Per-field `TP/(TP+FP)`, `TP/(TP+FN)`, `2PR/(P+R)` plus Macro-F1 and Micro-F1 (`total_sen` uses strict `0 sen` tolerance) |
| Joint & exact-match accuracy | Per-field normalized exact match, Ledger-Critical (`company + date + total_sen`), and All-4 VLM exact match on `hf_test` |
| ANLS & Character Error Rate | Average Normalized Levenshtein Similarity (`company`, `address`) and `(S + D + I) / N_chars` |
| Line-item extraction | 1-to-1 matched item instances (exact `line_total_sen` + description similarity `≥ 0.80`): Precision, Recall, and F1 |
| Confidence calibration (`ECE`) | Expected Calibration Error (`M = 10` bins) validating Review warning thresholds (`p < 0.80`) |
| Math pass & review rate | Percentage passing full amount reconciliation and percentage requiring user correction |
| End-to-end completion | Percentage of test receipts whose final confirmed ledger totals match original evidence |
| Duplicate performance | Tier A/B/C true duplicate Precision/Recall/F1 and false hard-blocks on distinct purchases |
| On-device & batch latency / RAM | Target midrange Android warm scan `p50 ≤ 3.5 s`, `p95 ≤ 6.0 s`, memory delta `≤ 350 MB` (`M2` head `< 50 MB`); offline desktop batch ML evaluation `p50 ≤ 5.0 s`, peak RSS `≤ 1,024 MB` |

For FYP1, prioritize total/date correctness after review, reliable duplicate prevention, exact integer-sen database arithmetic, and responsive on-device UX (`60 fps` UI thread during background `Isolate` scanning). Always record real measured device numbers separately from targets.

### 12.3 Demonstration dataset and procedure

Prepare a clean demo database on the **target Android smartphone** (with laptop switched off or disconnected, Wi-Fi and mobile data **OFF** / airplane mode **ON**). Use verified sample receipts stored on the phone and synthetic financial amounts. Demonstrate:

1. Cold-launch the installed PocketLedger AI mobile app in airplane mode.
2. Create a 14-week semester and allocate budgets.
3. Add expected PTPTN and mark a scholarship as received.
4. Scan or import a readable receipt from camera/gallery and inspect the draft output.
5. Correct an uncertain field while zooming the original image, choose a category, and confirm.
6. Re-import the exact original and verify that spending stays unchanged.
7. Add a manual campus stall purchase and watch the Spending Donut and weekly/category limits update.
8. Mark pending aid partially received and show its effect on available funds.
9. Test PDF import, blurred warning/manual fallback, smooth in-place Expenses pill filtering, force-close persistence, and rollover in a test semester.

Capture phone screenshots, expected and observed amounts, on-device extraction timings and pass/fail results. Section 3.6 and the report wireframes are marked TBD, so use the final mobile screenshots to complete the documentation. Reconcile the report's original web-prototype note and objective count during report revision.

## 13. FYP2 technical extension path

Because FYP1 is already built as a standalone Flutter mobile application, **FYP2 extends the exact same codebase and SQLite database** via versioned schema migrations — zero rewrite required. After FYP1 validates the core expense ledger, implement the five enhancements in report §1.4:

| Feature | Proposed implementation |
| --- | --- |
| Academic Commitment Tracker | Add commitment and payment schedule entities for tuition, mahallah, textbooks and academic projects. Link paid obligations to expense transactions so each payment impacts available funds once. |
| Receipt-to-Budget Automation | Add a document type classifier and specialized parsers for QR payment confirmations and supported bank exports. Match imported records against verified paper receipts using reference, amount, merchant and date/time evidence. Suggest categories with rules trained/evaluated on confirmed categories and allow correction. |
| Essential Reserves | Store reserved amounts and planned essential obligations, compute remaining reserves and available discretionary funds. When a reserved expense is paid, release the corresponding reserve and record the payment once. |
| Safe-to-Spend and Financial Runway | Use cleared funds, unpaid commitments, reserves, weeks remaining and observed essential/discretionary spending to estimate an allowance and depletion date. Explain assumptions and handle zero spending and negative available funds. |
| Weekly Check-in and Smart Alerts | Summarize spending by week, compare pace with planned allocation, surface meaningful thresholds and expose local trend charts. Store acknowledgements and thresholds locally. |

Suggested dependency order: commitments and reserves, automated import/category classification, forecasting, then weekly alerts, plus optional SQLCipher encryption and biometric unlock.

## 14. Definition of FYP1 completion

A complete FYP1 demonstration runs the **standalone offline Flutter mobile application on a physical smartphone in airplane mode** (with no laptop server). Show JPG, PNG and PDF extraction, editable review with zoomable original, manual entry, duplicate handling, pending and partially received funding, Spending Donut dashboard, smooth in-place Expenses pill filtering, and the 14-week budget. Include a saved correction and a holiday expense. Force-close and relaunch the app to verify SQLite persistence.

Deliver the Flutter source and installable APK, build/setup instructions, SQLite migration, `F1–F24` test evidence, offline ML benchmark bundle + measured on-device phone benchmarks, and mobile screenshots.

## 15. Local source index

- FYP1 Progress Report (`docs/current_progress/FYP 1.pdf`), abstract, sections 1.3–1.6 and 3.2–3.6, Figures 1–7, Appendix B.
- Module 1 meeting update (`docs/03_MODULE1_PM_MEETING_UPDATE_AND_PIPELINE.md`).
- Receipt extraction methodology and failure analysis (`docs/receipt_extraction_methodology_and_failure_analysis.docx`).
- Current version issues and Tesseract limitations (`docs/01_CURRENT_VERSION_ISSUES_AND_TESSERACT_LIMITATIONS.md`).
- Receipt AI training blueprint (`docs/02_HOW_TO_TRAIN_A_STATE_OF_THE_ART_RECEIPT_AI.md`).
- Earlier master project blueprint (`docs/pocketledger_ai_master_blueprint_full_code.md`).
- RapidOCR v2 source and results (`project_versions/p2_rapidocr 2/README.md`), pipeline (`project_versions/p2_rapidocr 2/pipeline.py`), layout parser (`project_versions/p2_rapidocr 2/layout_parser.py`), web routes (`project_versions/p2_rapidocr 2/app.py`) and benchmark results (`project_versions/p2_rapidocr 2/RAPIDOCR_RESULTS.md`).
- Android Module 1 prototype (`project_versions/module1/README.md`) and hosted OCR experiment (`project_versions/p2_rapidocr_host_test/README.md`).
