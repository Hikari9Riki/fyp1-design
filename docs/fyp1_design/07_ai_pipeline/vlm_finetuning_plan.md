# Receipt AI fine-tuning and model training plan

Design v4 adds a reproducible fine-tuning and model-selection plan for PocketLedger AI's receipt scanner, grounded in the Malaysian thermal receipt dataset [amohseni/receipt_VLM_information_extraction](https://huggingface.co/datasets/amohseni/receipt_VLM_information_extraction) ([interactive dataset viewer](https://huggingface.co/datasets/amohseni/receipt_VLM_information_extraction/viewer)). All extraction results remain draft suggestions inside the mandatory human Review screen before any expense can change the student's ledger.

## 1. Problem statement and baseline motivation

Hand-written layout heuristics over raw OCR struggle to generalize reliably to unseen Malaysian thermal receipts, faded dot-matrix print, skew, and varied summary layouts:

- **Archived RapidOCR v2 baseline (`p2_rapidocr 2`):** Passed the arithmetic check on `11/20` inputs (including the repeated file pair `10` and `12`), missed totals on `3` receipts (inputs `2`, `17`, and `18`), and misread faint totals such as `RM91.75` for printed `RM97.75` (input `20`). See [research notes](../02_research/README.md).
- **Merchant-disjoint local thermal evaluation (`19` unique receipts, `11` merchants):** In the deskewed + adaptive-fallback RapidOCR run (`reports/EVALUATION.md`), rule-tuned extraction reached `13/13 (100.0%)` exact `total_sen` on the `7` development merchants, but dropped to **`3/7 (42.9%)`** on **`4` completely unseen held-out merchants** (missing `4` faded totals; combined `16/20`, arithmetic pass `13/20`, item F1 `87.2%`, median latency `8,801 ms`).
- **Hardware constraint:** Unquantized `3B` vision-language models (such as local Ollama `qwen2.5vl:3b`) exceed the memory and compute envelope of typical `7.5–8 GB` RAM CPU-only student laptops (Intel UHD integrated graphics) and cannot ship inside an offline mobile app.

**Design objective:** Fine-tune compact models **offline on desktop / cloud GPU** (`ml/` Python pipeline — Google Colab / Kaggle T4 or L4), export quantized runtime artifacts (**`assets/models/receipt_hybrid_v2.onnx` + `calibration_v2.json`**, with optional ONNX INT8 VLM candidate), and run **100% offline inside the standalone FYP1 Flutter mobile app** via `ONNX Runtime Mobile` (within on-device Android `p50 ≤ 3.5 s` / `p95 ≤ 6.0 s`, memory delta `≤ 350 MB`, head `< 50 MB`, and offline desktop batch evaluation `p50 ≤ 5.0 s`, peak RSS `≤ 1,024 MB`) — without removing the student Review step.

## 2. Primary dataset specification

| Property | Verified value |
| --- | --- |
| Dataset ID | `amohseni/receipt_VLM_information_extraction` |
| Viewer URL | https://huggingface.co/datasets/amohseni/receipt_VLM_information_extraction/viewer |
| Storage format & size | Parquet (`~501.3 MB` download, `~578.6 MB` uncompressed) |
| Splits | `train`: **`870`** receipts · `test`: **`97`** receipts (**`967`** total) |
| Receipt domain | Malaysian thermal retail receipts (SROIE-derived: `SDN BHD`, `PERNIAGAAN`, Malaysian addresses such as Selangor / Shah Alam, `RM` decimals, `DD/MM/YYYY` and `DD-MM-YYYY` dates) |
| Columns | `image` (variable-resolution RGB scan, e.g. `584×1024`, `705×1474`), `prefix` (extraction instruction prompt), `suffix` (ground-truth dictionary string) |

### 2.1 Ground-truth label format quirk

The `suffix` column stores a **Python single-quoted dictionary literal**, for example:

```python
"{'company': 'SWC ENTERPRISE SDN BHD', 'date': '08/01/2018', 'address': 'NO. 5-7, JALAN MAHAGONI 7/1, SEKSYEN 4, BANDAR UTAMA, 44300 BATANG KALI, SELANGOR.', 'total': '8.00'}"
```

It is **not** strict RFC 8259 JSON. The loader must parse every `suffix` safely with `ast.literal_eval()` (never `eval()`), validate the 4 required keys (`company`, `date`, `address`, `total`), reject malformed entries into a quarantine log, and re-serialize canonical UTF-8 JSON before training or scoring.

### 2.2 Data hygiene, canonicalization, and leakage prevention

1. **Text normalization:** Apply Unicode `NFKC`, collapse repeated whitespace, and trim punctuation padding for `company` and `address`. Preserve original raw strings alongside canonicalized targets so display names remain readable.
2. **Date canonicalization:** Parse Malaysian formats deterministically (`DD/MM/YYYY`, `DD-MM-YYYY`, `DD.MM.YYYY`, `DD MMM YYYY`, `YYYY-MM-DD`) into ISO `YYYY-MM-DD`. Flag ambiguous numeric dates where both day and month are `≤ 12` unless disambiguated by dataset convention (`DD/MM/YYYY` for Malaysian SROIE).
3. **Exact monetary parsing:** Convert `total` strings (stripping `RM`/`MYR`, commas, and trailing noise) using Python `Decimal` into integer `total_sen` (`100 sen = RM1`). Reject negative or excessive-precision values.
4. **Cross-split deduplication and leakage audit:** Before any training run, compute three keys across `train (870)`, `test (97)`, and the `19` unique local campus receipts:
   - Exact file bytes `SHA-256`
   - Perceptual image hash (`pHash`, flagging Hamming distance `≤ 6`)
   - Canonical purchase tuple `(normalized_company, date_iso, total_sen)`
   Any near-duplicate group bridging `train` and `test` must be quarantined or placed wholly inside one split. Report metrics on both the raw official `n = 97` denominator and the deduplicated denominator when overlaps are found.
5. **Merchant-disjoint split strategy:** Partition the `870` training rows by normalized merchant stem (preventing the same chain/outlet template from appearing in both training and validation):

| Split name | Source | Size | Purpose |
| --- | --- | ---: | --- |
| `train_ft` | `amohseni` `train` (90%, merchant-disjoint) | `783` | Model weight updates and weak-alignment training |
| `val_ft` | `amohseni` `train` (10%, merchant-disjoint) | `87` | Early stopping, hyperparameter selection, confidence calibration |
| `hf_test` | `amohseni` official `test` (frozen) | `97` | Final held-out Malaysian thermal receipt benchmark (touched once per candidate) |
| `campus_ood` | Local student thermal receipts (private/redacted) | `19` unique (`20` files) | Out-of-distribution generalization benchmark; pair `10/12` retained for Tier-A duplicate check |
| `synthetic_suite` | Controlled edge-case fixtures | `9` | Regression tests (blur, long slip, discrepancy, re-encoded duplicate, adversarial text) |

### 2.3 Schema bridge to PocketLedger draft contract

`amohseni/receipt_VLM_information_extraction` annotates **4 document-level fields** and provides **no 2D bounding boxes**. PocketLedger AI's [draft contract](../TECHNICAL_DEVELOPMENT_PLAN.md#45-receipt-data-contract) (`schema_version = 1`) also supports `invoice_id`, `time`, `items[]`, and summary adjustments (`subtotal_sen`, `discount_sen`, `tax_sen`, `service_sen`, `rounding_sen`), plus `field_evidence` polygons for UI review.

| Dataset key (`amohseni`) | Draft contract field | Auxiliary supervision needed? |
| --- | --- | --- |
| `company` | `header.company_name` | No — directly supervised |
| `date` | `header.date` (`YYYY-MM-DD`) | No — directly supervised |
| `address` | `header.address` | No — directly supervised |
| `total` | `summary.total_sen` (integer sen) | No — directly supervised |
| *(absent)* | `header.invoice_id`, `header.time` | Yes — keep RapidOCR layout parser / add annotated dev receipts |
| *(absent)* | `items[]`, `subtotal_sen`, `tax_sen`, `service_sen`, `rounding_sen` | Yes — auxiliary CORD-v2 subset, synthetic receipts, or annotated local dev set |
| *(absent)* | `field_evidence` polygons | Yes — supplied by RapidOCR boxes in the Hybrid track |

## 3. Two-track architecture and model training plan

```mermaid
flowchart LR
    DS["HF Dataset (n=870 train / 97 test)"] --> HYG["Hygiene + Dedup + Canonical JSON"]
    LOCAL["Campus OOD (n=19) + Synthetic (n=9)"] --> EVAL["Frozen Eval Suite (P/R/F1/Acc/ANLS)"]
    HYG --> SPLIT["Merchant-Disjoint Split (783 / 87 / 97)"]
    SPLIT --> M0["M0: RapidOCR + Rule Parser Baseline"]
    SPLIT --> T1["Track A (M1): Compact VLM (Florence-2 / Donut) ONNX INT8"]
    SPLIT --> TEACHER["Teacher: Qwen2.5-VL-3B QLoRA (Colab GPU only)"]
    TEACHER -.->|"Distill / pseudo-labels"| T1
    SPLIT --> ALIGN["Weak Align GT to RapidOCR Polygons"]
    AUX["Aux Item Labels (CORD-v2 / Synthetic)"] --> ALIGN
    ALIGN --> T2["Track B (M2): Hybrid RapidOCR + ONNX Box Extractor"]
    T2 --> FALL["Selective M1 Fallback (if p < 0.80 or math fail)"]
    T1 --> FALL
    M0 --> EVAL
    T1 --> EVAL
    FALL --> EVAL
    EVAL --> GATE["Promotion Gate -> Draft Contract (v1) -> Human Review"]
```

### 3.1 Candidate models

| ID | Architecture | Approx. size (INT8 / disk) | Runtime target | Strengths & limits |
| --- | --- | ---: | --- | --- |
| **M0** | Offline OCR boxes + deterministic Dart/Python spatial rule parser | Existing (`~20 MB`) | On-device Flutter fallback & offline baseline | Preserves bounding boxes and `items[]`; brittle total/date rules on unseen merchants (`3/7` on `campus_ood` held-out) |
| **M1** | **Track A — Compact End-to-End VLM:** `microsoft/Florence-2-base` (`0.23B`) and/or `naver-clova-ix/donut-base` (`0.20B`) fine-tuned directly on `image → JSON` | `~220–280 MB` ONNX INT8 | Offline desktop / future high-RAM mobile fallback | Reads faded/skewed thermal text without intermediate OCR error cascade; no native `items[]` or polygon boxes unless multi-task trained |
| **Teacher** | `Qwen2.5-VL-3B-Instruct` with 4-bit QLoRA (`r=16, alpha=32`) | Cloud GPU only | Not shipped on phone | Accuracy upper-bound benchmark on `hf_test` and offline teacher for pseudo-labelling ambiguous OCR crops |
| **M2** | **Track B — Hybrid Extractor (Recommended FYP1 mobile default):** On-device offline OCR boxes + fine-tuned ONNX row-role classifier & candidate `total_sen` reranker (`receipt_hybrid_v2.onnx`, `103.7 KB`) | `< 50 MB` head (`103.7 KB` MLP/logistic ONNX) | **On-device Flutter (`ONNX Runtime Mobile`)** & offline desktop evaluation | Keeps exact `field_evidence` polygons and `items[]` recovery; triggers M1 fallback only when supported and confidence `< 0.80` or math fails |

### 3.2 Track A — Compact VLM fine-tuning (`Florence-2-base` / `Donut-base`)

1. Serialize canonical target JSON with deterministic key order:
   `{"company":"...","date":"YYYY-MM-DD","address":"...","total_sen":800}`
2. Aspect-preserving resize + white padding to `1280×960` so tall thermal receipts keep readable decimals without horizontal distortion.
3. Fine-tune on `train_ft (783)` with `2.0×` token cross-entropy weighting on `total_sen` and `date` spans (accounting-critical tokens).
4. Evaluate exact constrained JSON decoding (greedy / beam width `1`) on `val_ft (87)` after every epoch.
5. Export the best checkpoint to **ONNX** with dynamic INT8 quantization (`per_channel=True`) and benchmark **FP16/FP32 vs INT8** accuracy delta before promotion (reject INT8 if `total_sen` F1 drops by more than `0.01`).

### 3.3 Track B — Hybrid `RapidOCR` + box classifier fine-tuning (recommended)

1. Run `RapidOCR 3.10` offline on every image in `train_ft (783)` and `val_ft (87)` using the exact [preprocessing stages](preprocessing.md) used in production.
2. **Weak-label alignment:** Match `amohseni` ground-truth strings onto OCR word/line polygons using normalized similarity + spatial priors:
   - `company`: highest-similarity rows in the top `35%` vertical band.
   - `address`: contiguous header rows below `company` matching postal code / `JALAN` / state / normalized token overlap.
   - `date`: exact canonical `YYYY-MM-DD` match across date-like regex candidates.
   - `total`: exact integer-sen match preferring rows near `TOTAL` / `JUMLAH` / `NET` / `AMOUNT` anchors in the bottom `45%` vertical band.
   Skip ambiguous training rows with conflicting/unmatched totals rather than injecting noisy labels.
3. Merge auxiliary line-item supervision (`CORD-v2` public receipt subset and/or synthetic + local dev item annotations) for `B/I-ITEM_DESC`, `B/I-ITEM_TOTAL`, and `B/I-INVOICE_ID` BIO tags.
4. Train the token/box classifier + candidate `total_sen` reranker over text tokens, normalized 2D coordinates `[x0, y0, x1, y1]`, OCR recognition confidence, relative vertical position, and binary keyword flags (`has_total_anchor`, `has_rm_prefix`, `matches_items_sum`).
5. **Selective fallback rule:** At inference time, run fast M2 first. Only invoke M1 compact VLM when `total_sen` is null, calibrated confidence `< 0.80`, `date` is null, or the [monetary audit](receipt_validation.md) flags a discrepancy. Reconcile disagreeing predictions by highlighting both candidates in Review instead of silently picking one.

## 4. Training recipe, augmentations, and hyperparameters

| Setting | Compact VLM full FT (`M1`) | Teacher QLoRA (`Qwen2.5-VL-3B`) | Hybrid box classifier (`M2`) |
| --- | --- | --- | --- |
| Training hardware | Cloud GPU (T4 16 GB / L4 24 GB) | Cloud GPU (L4 24 GB / A100) | Cloud GPU or CPU (`< 20 min`) |
| Input representation | RGB aspect-padded `1280×960` | Dynamic resolution (`max_pixels ≤ 1.2M`) | RapidOCR tokens + 2D boxes `[0..1000]` |
| Optimizer | `AdamW` (weight decay `0.01`) | `PagedAdamW8bit` (`r=16, alpha=32`) | `AdamW` (weight decay `0.01`) |
| Learning rate & schedule | `3e-5`, cosine, `5%` warmup | `2e-4`, cosine, `5%` warmup | `5e-5` (Transformer) / `1e-3` (BiLSTM-MLP), cosine |
| Effective batch size | `16` (micro-batch + grad accum) | `16` | `16` |
| Epochs & early stopping | `12` max, patience `3` on `val_ft` Ledger-Critical Macro-F1 | `6` max, patience `2` | `20` max, patience `4` |
| Precision | `bf16` (fallback `fp16`) | `4-bit NF4` + `bf16` compute | `fp32` / `bf16` |
| Critical-field loss weight | `2.0×` on `total_sen` & `date` tokens | `2.0×` on `total_sen` & `date` tokens | Class-weighted CE (`3.0×` on `TOTAL`/`DATE`) |
| Decoding / inference | Greedy (`beam=1`), schema-constrained JSON | Greedy, temperature `0.0` | Argmax BIO + calibrated softmax reranker |
| Reproducibility seeds | `42`, `1337`, `2026` (report mean ± std) | `42` | `42`, `1337`, `2026` (report mean ± std) |

### 4.1 Receipt-safe augmentation policy

Thermal receipts are orientation-sensitive and edge-sensitive. Only apply transformations that resemble real student smartphone captures:

- **Allowed:** Small rotation (`±5°`), mild perspective warp (corner jitter `≤ 0.04`), uneven shadow/lighting gradients, thermal-fade contrast reduction (`alpha ∈ [0.65, 1.25]`), slight Gaussian or motion blur (`σ ≤ 1.2`), and JPEG re-compression (`Q ∈ [55, 90]`).
- **Forbidden:** Horizontal or vertical flips (breaks reading order and digit shapes), aggressive random crops that truncate top merchant headers or bottom totals, and heavy binary thresholding that erases faint decimal points.

## 5. Confidence calibration and draft integration

1. **Temperature scaling:** Fit a scalar temperature `T` per field head on `val_ft (87)` minimizing negative log-likelihood, then verify reliability with Expected Calibration Error (`ECE`, `M = 10` bins) defined in the [ML evaluation protocol](evaluation_metrics.md).
2. **Consumer warning mapping:** Map calibrated field confidence `< 0.80` (or any arithmetic mismatch) directly to v3 plain-language Review prompts (`Check this amount`, `Confirm purchase date`, `Check store name`) — never display raw logit floats or model IDs to students.
3. **Pluggable `ReceiptExtractor` interface:** Keep `lib/data/ocr/receipt_extractor.dart` (Dart on-device) and `ml/` benchmark scripts behind a clean provider contract (`rule_fallback` | `hybrid_onnx` | `compact_vlm_onnx`) emitting the exact unchanged `schema_version = 1` draft JSON. Store the model version string inside internal benchmark metadata and audit logs only.
4. **No auto-posting guarantee:** Even at calibrated confidence `0.99` and `math_passed = true`, every scanned receipt opens as a `draft` requiring explicit student confirmation before entering the expense ledger.

## 6. Model promotion gate

A fine-tuned model (`M1` or `M2`) replaces the `M0` baseline default **only if every gate passes**:

1. Improves **Ledger-Critical Macro-F1** (`company_name`, `date`, `total_sen`) over `M0` on **both** `hf_test (n = 97)` and `campus_ood (n = 19)`.
2. Improves or matches `0-sen` exact-match **Accuracy** and **F1** on `total_sen` without introducing more than `1` new hallucinated non-null prediction on blurred/blank fields.
3. Meets **both** offline desktop batch evaluation budgets (`p50 ≤ 5.0 s`, `p95 ≤ 8.0 s`, peak RSS `≤ 1,024 MB`) **and** on-device Android mobile gates (warm scan `p50 ≤ 3.5 s`, `p95 ≤ 6.0 s`, memory delta `≤ 350 MB`, bundled `M2` head `< 50 MB`) in airplane mode (`F18`, `F23`).
4. Preserves `items[]` F1 within `≥ 0.0` delta of `M0` (no regression on itemized supermarket receipts) and passes functional tests `F1–F4`, `F18`, and `F23` in [test cases](../08_testing/test_cases.md).
5. Produces a clean, reproducible evaluation bundle (`evaluation.json` + redacted `EVALUATION.md`) recording commit hash, dataset revision/SHA, quantization mode, seeds, hardware specs, and full confusion counts (`TP`, `FP`, `FN`, `TN`).

## 7. FYP1 Flutter on-device bundling & FYP2 tuning

- `M2` (on-device offline OCR text boxes + compact `103.7 KB` `assets/models/receipt_hybrid_v2.onnx` + `calibration_v2.json`) bundles **directly into the FYP1 standalone Flutter mobile app** via `ONNX Runtime Mobile` inside a background Dart `Isolate` (`F18`, `F23` in [standalone Flutter architecture](../06_system_architecture/system_architecture.md)).
- Validate quantized latency, peak mobile RAM, Python-to-Dart ONNX parity (`max_diff < 1e-4`), and battery impact on a physical Android phone in airplane mode using the same `campus_ood` and `synthetic_suite` fixtures. FYP2 can ship improved `.onnx` weights via a drop-in asset update without changing the `schema_version = 1` draft contract.

[ML evaluation protocol](evaluation_metrics.md) · [OCR extraction](ocr_extraction.md) · [Preprocessing](preprocessing.md) · [Review and validation](receipt_validation.md)
