# Extracting a receipt draft

Execute extraction inside a **background Dart `Isolate`**, reusing one lazily initialized on-device engine instance and serializing concurrent scans to bound mobile memory. Bundle all OCR and ONNX weights inside Flutter `assets/models/` before offline airplane-mode verification. (The archived `project_versions/p2_rapidocr 2/requirements.txt` RapidOCR 3.10.0 configuration remains the offline Python training/benchmark baseline in `ml/`.)

| Stage | Implementation | Evidence to retain |
| --- | --- | --- |
| Recognition | Read each enhanced page into text, polygon and score triples | Page index, original string and polygon |
| Rows | Group by vertical position and sort left to right | Row order and token positions, marking approximated coordinates |
| Header | Detect merchant, dates, invoice and optional address | Matched label and candidate source row |
| Items | Reconstruct wrapped descriptions, quantity, unit price, item discounts and line totals | Printed amounts and separately marked inferred values |
| Summary | Identify subtotal, tax, service, rounding, total and payment | Competing totals, missing values and confidence flags |

Adapt the spatial row-grouping, header/item/summary heuristics, and numbered table recovery proven in `project_versions/p2_rapidocr 2/layout_parser.py` and `numbered_table.py` into pure Dart fallback logic (`M0`) paired with the bundled fine-tuned ONNX head (`M2`). Parse decimal strings into 64-bit Dart `int` (`*_sen`) using an exact fixed-point parser at the boundary. Keep a missing total `null`.

Map the result to the [draft contract](../TECHNICAL_DEVELOPMENT_PLAN.md#45-receipt-data-contract). The scanner service persists the draft and opens Review while retaining raw evidence separately. For a missing mandatory field, point the form to the source row or page where possible.

### Pluggable on-device extractor boundary (v5 Flutter)

Wrap extraction behind a Dart `ReceiptExtractor` interface in `lib/data/ocr/receipt_extractor.dart` so the default **hybrid on-device extractor (`M2`)** — offline OCR text boxes (bundled Latin `google_mlkit_text_recognition` v2 or bundled `PP-OCR` ONNX) + **`assets/models/receipt_hybrid_v2.onnx` (`103.7 KB`) & `calibration_v2.json`** via `onnxruntime` / `flutter_onnxruntime` — sits cleanly alongside the pure Dart rule fallback (`M0`) and any future compact VLM ONNX INT8 candidate (`M1`) described in the [fine-tuning plan](vlm_finetuning_plan.md). Every provider emits the same `schema_version = 1` draft JSON, calibrated confidence values, and optional `field_evidence` polygons — and is promoted only after passing the [ML evaluation protocol](evaluation_metrics.md).
