# PocketLedger AI — Technical development plan

Prepared 19 December 2026 for FYP1 implementation and FYP2 continuity.

## Current platform decision

**FYP1 deliverable — functional Flask web prototype.** Use a local laptop browser to demonstrate all five features, including real receipt extraction, user corrections and persistent ledger updates. Design the interface for mobile widths first and adapt it to the laptop screen.

**Final product — standalone Flutter mobile application.** Run capture, OCR, duplicate checks, expense recording, funding and budgeting on the phone. The installed app must work with the laptop switched off and the phone offline. The Flask stack in this document describes the FYP1 prototype. See the [implementation handoff](06_system_architecture/system_architecture.md#standalone-flutter-application) for what carries forward.

## 1. Project direction

PocketLedger AI is a privacy-first financial management application for Malaysian university students, initially targeting IIUM. Students may receive PTPTN, scholarships, zakat, family allowances and wages irregularly during a 14-week semester. The system combines receipt digitization with a verified expense ledger so that students can understand their available funds, expected aid, and spending against their semester plan.

The latest FYP1 progress report (`docs/current_progress/FYP 1.pdf`) is the controlling specification for development. Its abstract and sections 1.3–1.5 and 3.3 define a local web application running Flask, SQLite, OpenCV and RapidOCR with ONNX Runtime on a laptop CPU. Five features form the FYP1 deliverable.

| FYP1 feature | Technical deliverable |
| --- | --- |
| AI Receipt Scanner | Local image/PDF decoding, OpenCV preprocessing, RapidOCR text recognition and structured receipt extraction |
| Editable Digital Receipt | Draft receipt review, image preview, highlighted uncertain fields, edit controls and manual expense entry |
| Duplicate Detection | SHA-256 file fingerprints, merchant-scoped invoice references and normalized transaction fingerprints checked before commit |
| Student Funding Aid Tracker | Record aid sources, expected amounts, expected payment dates, actual receipt dates and pending/received status |
| Smart Semester Budget | Semester setup, category allocations, weekly planned versus actual spending, received-funds balance and rollover |

The semester budget and funding tracker are essential parts of the MVP. A successful OCR demonstration alone establishes only the first part of the system.

The report's scope section places academic commitments, QR and bank statement parsing, essential reserves, safe-to-spend forecasting and weekly alerts in FYP2. Figure 7 (pp. 27–28) also shows peer expense splitting, fee payment, reserves and well-being check-ins as an expanded product vision. Implementation of those flows should be scheduled through the later requirements process. The older master blueprint (`docs/pocketledger_ai_master_blueprint_full_code.md`) describes an earlier four-module mobile architecture with liability, reconciliation and tax features. Its receipt-ingestion work remains relevant, while the current report sets the FYP1 database and product boundaries.

The report specifies Waterfall, with requirements, logical design, implementation, verification and documentation as successive deliverables. The development phases below preserve that sequence and use tested integration milestones within implementation.

## 2. What exists in the workspace

The directory contains several OCR experiments and two Android prototypes. The most useful FYP1 implementation base is p2_rapidocr 2 (`project_versions/p2_rapidocr 2`), because it implements the Python/Flask stack prescribed by the report and includes a browser interface, a benchmark suite and real receipt test outputs.

| Component | Existing implementation | Work required |
| --- | --- | --- |
| Image quality and preprocessing | `pipeline.py`: Laplacian variance, conservative perspective warp, blended CLAHE contrast | Add validated PDF rasterization, orientation handling, resource limits and quality regression tests |
| OCR and layout extraction | `pipeline.py`, `layout_parser.py`, `numbered_table.py`: RapidOCR, OCR box grouping, metadata, multiline items and summary parsing | Preserve bounding boxes/confidence for review, strengthen money parsing and test failure cases |
| Web receipt UI | `app.py`, `templates/index.html`: camera, upload, sample previews, OCR output and staging history | Turn output display into an editable form with an explicit confirmation action |
| Staging | `ingestion.sqlite3`: existing `scans(invoice, digest, payload)` table | Create the semester-aware relational schema and a draft-to-confirmed transaction workflow |
| Deduplication | `compute_dedup_keys()`, `ingest()`: uppercase invoice ID and SHA-256 of merchant/date/total | Add original-file SHA-256, scope invoice IDs by merchant, recalculate fingerprints from confirmed values, enforce uniqueness atomically |
| Funding aid | No implementation identified in the local RapidOCR application | Build funding service, DB records, status changes and UI |
| Semester budget | No implementation identified in the local RapidOCR application | Build semester/category setup, weekly aggregation, dashboard and rollover |
| Android prototypes | `module1/` and `p2_rapidocr_android/` use Capacitor, a JavaScript parser and ML Kit | Reference examples for camera and offline behaviour. Build the final interface in Flutter. |
| Hosted experiment | `p2_rapidocr_host_test/`: Docker and reduced-memory CPU OCR settings | Reuse useful performance tuning after benchmarking locally |

The current Flask upload routes call `ingest()` automatically. It saves qualifying results in the staging table and rejects lower-confidence results. The report requires a review-before-save workflow. We will change the integrated application so every scan first becomes a draft, with a separate confirmation endpoint. A draft has no impact on actual spending.

Previous experimentation established useful lessons. The failure analysis (`docs/receipt_extraction_methodology_and_failure_analysis.docx`) and Tesseract post-mortem (`docs/01_CURRENT_VERSION_ISSUES_AND_TESSERACT_LIMITATIONS.md`) identify the loss of spatial layout, multiline descriptions, decimals and faint thermal characters as common sources of error. The Module 1 meeting update (`docs/03_MODULE1_PM_MEETING_UPDATE_AND_PIPELINE.md`) proposes conservative enhancement, amount audits and duplicate checks. The model training blueprint (`docs/02_HOW_TO_TRAIN_A_STATE_OF_THE_ART_RECEIPT_AI.md`) describes a research path for later accuracy improvement.

The recorded RapidOCR benchmark (`project_versions/p2_rapidocr 2/RAPIDOCR_RESULTS.md`) reports 11 of 20 inputs passing the arithmetic audit, compared with 3 of 20 in the earlier run. Median latency was 6.21 seconds, with peak resident memory of 382.2–580.0 MB in fresh CPU workers. Inputs 10 and 12 are the same photo. These are historical measurements on the test laptop. A balanced receipt can still have incorrect text or prices. The evaluation needs verified ground truth before reporting field-level accuracy.

## 3. Application architecture

Use one local Flask application, with Python services for business logic and SQLite for persistence. Jinja templates and local CSS/JavaScript provide the browser interface. A browser sends requests to the Flask service on the same computer. OCR and data processing occur in the Python process on the student's machine.

```mermaid
flowchart TD
    U[Student in local browser] --> W[Flask controllers and Jinja UI]
    W --> S[Receipt scan service]
    S --> P[Image and PDF decoding]
    P --> CV[OpenCV preprocessing]
    CV --> OCR[RapidOCR with ONNX Runtime CPU]
    OCR --> R[Spatial receipt parser and audit]
    R --> D[Editable receipt draft]
    D --> W
    W --> E[Expense confirmation or manual entry]
    E --> X[Validation and duplicate service]
    W --> F[Funding aid service]
    W --> B[Semester budget service]
    X --> DB[(Local SQLite database)]
    F --> DB
    B --> DB
    S --> FS[Private local receipt files]
    DB --> B
    B --> U
```

| Layer | Responsibility |
| --- | --- |
| Browser | Upload, review fields, display errors, funding forms, category controls and dashboard |
| Flask controller | Validate requests, call services, return HTML/JSON, enforce confirmation workflow |
| OCR service | Decode documents, enhance images, run OCR, return structured suggestions with evidence |
| Expense service | Validate confirmed values, identify duplicates, save expense and receipt association |
| Funding service | Manage pending/received aid and actual disbursements |
| Budget service | Assign expenses to semester weeks, aggregate totals, calculate remaining funds and rollover |
| Persistence | SQLite migrations, constraints, parameterized queries and atomic writes |
| Local file storage | Original receipt documents and optional cached previews, identified by generated IDs |

Use SQLite connections per request with foreign keys enabled and a busy timeout. Keep expensive OCR outside database write transactions. Run one reusable OCR engine per processing worker and serialize OCR requests initially to limit CPU and memory contention. Serve the application on `127.0.0.1` by default. Package CSS, JavaScript, icons, fonts and OCR assets locally for offline use.

### 3.1 Development directory

Create a new integrated project at `project_versions/pocketledger_fyp1/` by copying the relevant code from RapidOCR v2. Retain the existing versions and benchmarks as development evidence. The following is a proposed directory layout for implementation.

```text
project_versions/pocketledger_fyp1/
├── app.py                       # Application factory / startup
├── config.py                    # Local paths and resource limits
├── requirements.txt             # Validated dependency versions
├── routes/
│   ├── receipts.py
│   ├── expenses.py
│   ├── funding.py
│   └── semesters.py
├── services/
│   ├── ocr.py                   # Engine initialization and extraction
│   ├── preprocessing.py         # Image/PDF normalization
│   ├── layout_parser.py         # Reuse current parser
│   ├── numbered_table.py        # Reuse current numbered layout parser
│   ├── receipt_audit.py
│   ├── deduplication.py
│   ├── expenses.py
│   ├── funding.py
│   └── budget.py
├── db/
│   ├── connection.py
│   └── migrations/
│       └── 001_initial.sql
├── templates/
│   ├── base.html
│   ├── dashboard.html
│   ├── scan.html
│   ├── review.html
│   ├── expenses.html
│   ├── funding.html
│   └── semester.html
├── static/
│   ├── css/
│   └── js/
├── instance/                    # Local database, receipt files, model cache
├── tests/
│   ├── test_layout.py
│   ├── test_receipts.py
│   ├── test_deduplication.py
│   ├── test_funding.py
│   ├── test_budget.py
│   └── test_integration.py
├── benchmark.py
└── README.md
```

Keep `instance/`, virtual environments, device-specific configuration, receipt images containing personal information and temporary files outside source control. The existing shared test images live in assets/receipt_images (`assets/receipt_images`).

## 4. Feature 1 — AI receipt scanner

### 4.1 Input and document handling

The scan interface accepts JPG/JPEG, PNG and PDF, through file selection and optionally camera capture. The Flask endpoint accepts multipart form data. Its first responsibility is validating size, supported type and successful decoding.

- Use the original uploaded bytes for SHA-256 before any transformation.
- Use a generated receipt ID and managed file path. The original filename is metadata.
- Validate actual content with an image or PDF decoder. Handle corrupt, encrypted or unsupported documents with a clear message.
- Begin with the existing 16 MiB request limit, a proposed 25-megapixel decoded-image limit and up to five PDF pages. Validate limits before allocating large arrays and tune them on the target laptop.
- Use a local PDF renderer such as PyMuPDF, with a dependency/license review during setup. Rasterize at approximately 200 DPI, subject to pixel limits. Process pages in order and identify each OCR box by page index.
- For multipage documents representing one receipt, combine pages in reading order and check the final summary. If multiple unrelated receipts appear in one PDF, ask the student to upload individual documents for separate expenses. This provides a practical MVP scope for PDF support.
- Store the original locally and generate scaled preview images for the browser. Use safe EXIF orientation handling before preprocessing.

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

### 4.3 Offline OCR with RapidOCR and ONNX Runtime

RapidOCR supplies detected text regions, recognized strings and model confidence values. Retain the existing lazy engine initialization and CPU execution configuration. The project currently pins `rapidocr==3.10.0` and uses ONNX Runtime. Validate and lock the complete tested dependency set, including NumPy, OpenCV, Flask and the selected PDF renderer.

During setup, provision model files and Python dependencies. The runtime must find all model files locally and produce a useful startup error if any are missing. Verify that inference works with networking disabled. Record the model identifiers, package versions and OCR configuration alongside benchmark results.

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

Use integer sen (100 sen = RM1) for accounting fields. Convert money from validated decimal strings using Python `Decimal`; reject malformed, excessive precision or negative expense totals. Signed discount and rounding values remain valid adjustments. Quantity can be fractional for weighed items and is represented separately.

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

### 4.7 Receipt AI fine-tuning path (v4)

To improve generalization to unseen Malaysian thermal receipts without breaking offline CPU or mobile constraints, v4 specifies a two-track fine-tuning plan using [amohseni/receipt_VLM_information_extraction](https://huggingface.co/datasets/amohseni/receipt_VLM_information_extraction) (`870` train / `97` test Malaysian receipts, split merchant-disjoint into `783` train / `87` val / `97` frozen test, plus `19` unique local campus receipts as `campus_ood`). Track A fine-tunes compact VLMs (`Florence-2-base` / `Donut-base`) exported to **ONNX INT8** (with `Qwen2.5-VL-3B-Instruct` QLoRA as a cloud teacher benchmark). Track B — the recommended production path — keeps `RapidOCR 3.10` bounding boxes and `items[]`, trains a compact **ONNX token/box classifier and total reranker** via weak alignment + auxiliary line-item supervision, and triggers Track A fallback selectively on low confidence or math failure. Both paths sit behind a pluggable `ReceiptExtractor` interface emitting the unchanged `schema_version = 1` draft contract for mandatory human Review. See [fine-tuning plan](07_ai_pipeline/vlm_finetuning_plan.md).

## 5. Feature 2 — Editable Digital Receipt and manual entry

The report's Activity and Sequence diagrams (pp. 24–25) establish the intended order of extraction, user correction, duplicate analysis, transaction commit and dashboard refresh.

```mermaid
sequenceDiagram
    actor Student
    participant UI as Browser UI
    participant API as Flask
    participant OCR as Local OCR Service
    participant DB as SQLite
    Student->>UI: Upload image/PDF
    UI->>API: POST /receipts/scan
    API->>OCR: Extract candidate receipt
    OCR-->>API: JSON, evidence and audit
    API->>DB: Store draft and file hash
    API-->>UI: Editable receipt
    Student->>UI: Review and correct fields
    UI->>API: POST /receipts/{id}/confirm
    API->>DB: Validate duplicate keys and commit
    alt Duplicate
        API-->>UI: Existing transaction warning
    else Unique, valid expense
        API-->>UI: Saved transaction ID
        UI->>API: GET /dashboard
        API-->>UI: Recalculated budget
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

If OCR fails, keep the document available for manual correction, offer retry and display the extraction error. If the browser closes during review, allow reopening a saved draft. A repeated confirm request for the same already-confirmed receipt returns the existing transaction result. Store corrected values separately from raw OCR evidence.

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

```python
import hashlib
import json
import unicodedata

def transaction_hash(merchant, date_iso, amount_sen, currency="MYR"):
    normalized = " ".join(
        unicodedata.normalize("NFKC", merchant).casefold().split()
    )
    payload = ["v1", normalized, date_iso, amount_sen, currency]
    return hashlib.sha256(
        json.dumps(payload, ensure_ascii=False, separators=(",", ":")).encode("utf-8")
    ).hexdigest()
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

Week 1 covers days 0–6. Week 14 covers days 91–97. Calculate dates in Python with the `datetime.date` type. Reports for historical semesters should use their own date range.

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

```python
def weekly_plan(planned_sen, weeks=14):
    quotient, remainder = divmod(planned_sen, weeks)
    return [quotient + (index < remainder) for index in range(weeks)]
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

## 10. Web routes and screen integration

Begin with Flask/Jinja and plain JavaScript for consistency with the existing prototype. Share a base template for navigation, currency formatting and form errors.

| HTTP method and proposed route | Purpose |
| --- | --- |
| GET `/` or `/dashboard` | Current semester summary, received/pending aid, category and weekly actuals |
| GET/POST `/semesters` | List or create a semester |
| GET/POST `/semesters/<id>/categories` | View and save category allocations |
| POST `/expenses/<id>/edit` | Save a reviewed correction with a revision check during an open term |
| POST `/semesters/<id>/close` | Validate and apply rollover to a new semester |
| GET `/receipts/new` | Scan or upload UI |
| POST `/receipts/scan` | Validate file, find matching file hash, extract and persist draft |
| GET `/receipts/<id>/review` | Open editable draft |
| POST `/receipts/<id>/confirm` | Validate reviewed fields, check duplicates, commit expense |
| POST `/receipts/<id>/discard` | Discard a draft |
| GET/POST `/expenses/manual` | Open and submit manual expense form |
| GET `/expenses` | Confirmed ledger with week and category filters |
| GET/POST `/funding` | List funding entries or create one |
| POST `/funding/<id>/receive` | Mark as received or record a partial disbursement |
| GET `/dashboard?semester_id=<id>` | Review a selected semester |

Use HTML forms or JSON consistently at each boundary. Use file streaming for previews and ensure all modifications are POST requests with CSRF protection. Use parameterized queries and escape recognized receipt text in templates. For JSON endpoints, return appropriate statuses such as 400/422 for invalid input, 409 for duplicate conflicts, 413 for oversize files and 503 for unavailable model dependencies. On successful HTML form submission, redirect to the saved record or dashboard.

The dashboard query can aggregate expenses per category and separately total received/pending aid. Avoid joining multiple one-to-many tables directly when summing, since funding and expense rows would multiply each other. Use separate aggregate queries or pre-aggregated common table expressions.

The UI should present scan/review, manual expense, funding and semester setup actions within the main navigation. Use a category breakdown and 14-week chart with readable labels, accessible form errors and responsive layouts. Render useful states for an empty semester, pending aid, missing category plan, no scans and overspending. Build with locally packaged assets to preserve offline use.

## 11. Implementation order and responsibilities

The report's Appendix B (pp. 31–32) divides responsibilities equally. Ameer owns the main frontend, funding and budget integration. Tengku owns technical architecture, schema integration, OCR, duplicate detection and system testing. Both review the shared data contracts and integration tests.

| Milestone | Work and output | Lead |
| --- | --- | --- |
| M1 — Establish baseline | New integrated Flask directory, pinned dependencies/model assets, preserved regression fixtures, local app startup | Tengku |
| M2 — Schema and semester foundation | Five-table migration, DB connection service, date/money rules, semester/category creation | Both |
| M3 — Scanner and draft review | Reuse RapidOCR pipeline, PDF handling, draft persistence, editable form, manual entry | Tengku (backend), Ameer (review UI) |
| M4 — Confirmed expense ledger | Final-field deduplication, atomic save, history and duplicate warning | Tengku |
| M5 — Funding and budget | Pending/received aid, partial receipt, 14-week aggregations, dashboard and rollover | Ameer |
| M6 — Integrated verification | OCR accuracy, duplicate cases, accounting invariants, restart/offline tests, cross-platform setup | Both |
| M7 — Demo and report | Final screenshots, benchmark tables, diagram alignment, installation instructions and seminar demonstration | Both |

The report lists Weeks 11–13 for development, seminar Week 12 on 21–25 December 2026 and report submission on 14 January 2027. These milestones are proposed work packages to prioritize within that schedule. For the seminar, aim to demonstrate a vertical slice: create a semester, log aid, scan one receipt, edit and confirm, block its duplicate, and show the dashboard update. Continue PDF testing, edge-case verification and documentation for the report submission.

### 11.1 Local environment and startup

The existing v2 README references a virtual environment that is absent from the inspected project folder. Create a new local environment for the integrated project after its source is copied and requirements are finalized.

```bash
cd project_versions/pocketledger_fyp1
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests
python app.py
```

For Windows use the corresponding `.venv\Scripts\activate` activation script. Select a Python version for which all tested dependency wheels are available. The historical README mentions Python 3.13. Verify the actual environment rather than assuming compatibility across operating systems. Use a consistent tested environment, document the model asset setup, and open the local browser address such as `http://127.0.0.1:8000`.

Setup downloads require internet access initially, or a prepared wheelhouse/model archive. The receipt workflow must operate offline after installation. The integrated app directory and new commands are implementation targets; the directory is not created by this planning document.

## 12. Testing, evaluation and acceptance criteria

The existing receipt set contains 20 input photos and 20 result/reference images. Establish manually verified labels from the original inputs, grouping visually duplicated or related captures so they cannot inflate accuracy metrics. Keep a fixed regression set and separate held-out receipts for generalization. Anonymize any personal information in academic evidence.

### 12.1 Functional acceptance tests

FYP1 covers F1–F22 and F24. F23 retains its original physical-phone purpose and belongs to the final Flutter milestone.

| Test | Action | Expected result |
| --- | --- | --- |
| F1 | Upload a clear JPG/PNG | Merchant/date/items/total appear in draft with previews. Available funds unchanged before confirm. |
| F2 | Upload a supported PDF | Local rasterization and extraction produce an editable draft for the receipt. |
| F3 | Upload malformed/oversized input | Useful error, no confirmed expense, no corrupted database record. |
| F4 | Upload faded or blurred receipt | Specific warnings, editable fields and manual fallback remain available. |
| F5 | Correct total/date and select category | Confirmed values, recalculated audit and hashes reflect edits. |
| F6 | Reupload identical file | Existing confirmed transaction shown. No new expense. |
| F7 | Photograph or re-encode same receipt | Business key detects matching candidate. |
| F8 | Same date/merchant/amount, distinct purchases | Warning and deliberate distinct-reference resolution when justified. |
| F9 | Double-click save or retry after interruption | One confirmed expense and one receipt linkage. |
| F10 | Add RM500 pending aid | Pending amount increases, available balance remains unchanged. |
| F11 | Mark aid received twice | Available balance increases by RM500 once. |
| F12 | Receive partial aid | Received and pending portions sum to the original expected amount. |
| F13 | Record expenditure on first/last calendar day | Correct week 1 or week 14; dates outside semester rejected. |
| F14 | Record manual expense | Category and semester totals update through the same business logic. |
| F15 | Spend above category/funds | Actual value and negative remaining amount shown accurately. |
| F16 | Close semester with positive remaining funds | Rollover transferred once, source history retained. |
| F17 | Restart Flask and browser | Confirmed expenses, drafts, funding and budgets persist. |
| F18 | Start the installed Flask prototype without Internet access | The browser, OCR models and SQLite workflows operate locally on the same laptop. |
| F19 | Log a purchase during a holiday | It counts in the dated budget week. |
| F20 | Correct an expense and retry | One transaction with the corrected value and balance. |
| F21 | Change week and category | Only the intended summaries change. Conflicting or closed edits are rejected. |
| F22 | Check repeats during creation and editing | Exact copies are blocked. Verified distinct purchases are counted once each. |
| F23 | Final Flutter app only · Launch on a phone in airplane mode with the laptop off | All five journeys work on the device. Saved data persists after relaunch. |
| F24 | FYP1 · Exercise the responsive Flask UI at compact and wide browser widths | Complete all five flows with local files and manual entry. Preserve the draft while resizing. |

Add tests for transaction rollback after a failed insert, invalid receipt links, cross-semester category IDs, malformed monetary text, malformed dates, same invoice from different merchants and backup/restore.

### 12.2 OCR and ML extraction evaluation

Record raw extraction accuracy before user correction separately from post-review confirmed accuracy, scored on frozen `hf_test (n=97)`, `campus_ood (n=19 unique)`, and `synthetic_suite (n=9)`. Full equations (`TP`/`FP`/`FN`/`TN`, Precision, Recall, F1, Macro/Micro-F1, Exact-Match Accuracy, ANLS, CER, and ECE) and target promotion gates are specified in the [evaluation protocol](07_ai_pipeline/evaluation_metrics.md).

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
| Latency & resource usage | Cold/warm `p50`/`p95` offline CPU time (`≤ 5.0 s` / `≤ 8.0 s` promotion gate), peak RSS (`≤ 1,024 MB`), and disk footprint |

For FYP1, prioritize total/date correctness after review, reliable duplicate prevention and exact database arithmetic. Propose a warm scan median below 10 seconds on the documented target laptop, and record actual results without treating the target as an achieved number. The historical 6.21-second median is a baseline for the existing v2 fresh-worker test, not an integrated result. Measure at least one image/PDF case while offline and verify no missing model assets or remotely hosted UI assets.

### 12.3 Demonstration dataset and procedure

On the demonstration laptop, start Flask, open the local URL and disconnect the Internet after setup. Show the compact layout first and expand it for the receipt comparison. Prepare a clean demo database, free from previous test expenses. Use verified sample receipts and synthetic financial amounts. Demonstrate:

1. Create a 14-week semester and allocate budgets.
2. Add expected PTPTN and mark a scholarship as received.
3. Upload a readable receipt and inspect model output.
4. Correct an uncertain field, choose a category and confirm.
5. Reupload the original and verify that spending remains constant.
6. Add a manual campus purchase and watch the weekly/category totals update.
7. Mark pending aid received and show its effect on current funds.
8. Demonstrate poor-quality/PDF handling, persistence after restart and rollover in a test semester.

Capture screenshots, expected and observed amounts, extraction timings and pass/fail results. Section 3.6 and the report wireframes are marked TBD, so use the final screenshots to complete the documentation. The survey is also marked TBD. Survey findings and any final accuracy results require actual data collection. Update the report's objective count (four stated, three bullets listed in section 1.3) and align Figure 7 with the FYP1/FYP2 boundary during report revision.

## 13. FYP2 technical extension path

After FYP1 has a dependable expense ledger and semester data, implement the five enhancements in the report's section 1.4. These are proposed designs that require requirements confirmation during FYP2.

| Feature | Proposed implementation |
| --- | --- |
| Academic Commitment Tracker | Add commitment and payment schedule entities for tuition, mahallah, textbooks and academic projects. Link paid obligations to expense transactions so each payment impacts available funds once. |
| Receipt-to-Budget Automation | Add a document type classifier and specialized parsers for QR payment confirmations and supported bank exports. Match imported records against verified paper receipts using reference, amount, merchant and date/time evidence. Suggest categories with rules trained/evaluated on confirmed categories and allow correction. |
| Essential Reserves | Store reserved amounts and planned essential obligations, compute remaining reserves and available discretionary funds. When a reserved expense is paid, release the corresponding reserve and record the payment once. |
| Safe-to-Spend and Financial Runway | Use cleared funds, unpaid commitments, reserves, weeks remaining and observed essential/discretionary spending to estimate an allowance and depletion date. Explain assumptions and handle zero spending and negative available funds. |
| Weekly Check-in and Smart Alerts | Summarize spending by week, compare pace with planned allocation, surface meaningful thresholds and expose local trend charts. Store acknowledgements and thresholds locally. |

Suggested dependency order: commitments and reserves, automated import/category classification, forecasting, then weekly alerts. Evolve the database with versioned migrations. Keep confirmed expense and funding records as the basis for financial reports.

The Flutter implementation should first reproduce the five validated prototype journeys offline. Use the same labelled inputs and accounting fixtures to compare results. The earlier Android prototypes provide camera-flow examples. Validate the on-device OCR integration independently.

## 14. Definition of FYP1 completion

A complete FYP1 demonstration runs the Flask prototype in a local browser. Show JPG, PNG and PDF extraction, editable review and manual entry, duplicate handling, pending and received funding, and the 14-week budget. Include a saved correction and a holiday expense. Restart Flask and reopen the browser to verify persistence.

Deliver the web prototype, setup instructions, migration, test evidence, measured laptop benchmarks and screenshots. Report F1–F22 and F24 for FYP1. Record F23 separately when the standalone Flutter app is available.

## 15. Local source index

- FYP1 Progress Report (`docs/current_progress/FYP 1.pdf`), abstract, sections 1.3–1.6 and 3.2–3.6, Figures 1–7, Appendix B.
- Module 1 meeting update (`docs/03_MODULE1_PM_MEETING_UPDATE_AND_PIPELINE.md`).
- Receipt extraction methodology and failure analysis (`docs/receipt_extraction_methodology_and_failure_analysis.docx`).
- Current version issues and Tesseract limitations (`docs/01_CURRENT_VERSION_ISSUES_AND_TESSERACT_LIMITATIONS.md`).
- Receipt AI training blueprint (`docs/02_HOW_TO_TRAIN_A_STATE_OF_THE_ART_RECEIPT_AI.md`).
- Earlier master project blueprint (`docs/pocketledger_ai_master_blueprint_full_code.md`).
- RapidOCR v2 source and results (`project_versions/p2_rapidocr 2/README.md`), pipeline (`project_versions/p2_rapidocr 2/pipeline.py`), layout parser (`project_versions/p2_rapidocr 2/layout_parser.py`), web routes (`project_versions/p2_rapidocr 2/app.py`) and benchmark results (`project_versions/p2_rapidocr 2/RAPIDOCR_RESULTS.md`).
- Android Module 1 prototype (`project_versions/module1/README.md`) and hosted OCR experiment (`project_versions/p2_rapidocr_host_test/README.md`).
