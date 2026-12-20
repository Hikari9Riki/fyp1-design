# Extracting a receipt draft

Reuse one local RapidOCR engine per worker and limit concurrent scans based on measured memory. Provision weights before the offline demo. The baseline uses RapidOCR 3.10.0 and CPU ONNX Runtime. Current dependencies (`project_versions/p2_rapidocr 2/requirements.txt`)

| Stage | Implementation | Evidence to retain |
| --- | --- | --- |
| Recognition | Read each enhanced page into text, polygon and score triples | Page index, original string and polygon |
| Rows | Group by vertical position and sort left to right | Row order and token positions, marking approximated coordinates |
| Header | Detect merchant, dates, invoice and optional address | Matched label and candidate source row |
| Items | Reconstruct wrapped descriptions, quantity, unit price, item discounts and line totals | Printed amounts and separately marked inferred values |
| Summary | Identify subtotal, tax, service, rounding, total and payment | Competing totals, missing values and confidence flags |

Adapt the layout parser (`project_versions/p2_rapidocr 2/layout_parser.py`) and numbered table recovery (`project_versions/p2_rapidocr 2/numbered_table.py`). The existing parser uses RM values in several fields. Convert reviewed decimal input into integer sen at the contract boundary. Keep a missing total null.

Map the result to the [draft contract](../TECHNICAL_DEVELOPMENT_PLAN.md#45-receipt-data-contract). The controller sends the draft to Review and retains raw evidence separately. For a missing mandatory field, point the form to the source row or page where possible.

### Pluggable extractor boundary (v4)

Wrap extraction behind a `ReceiptExtractor` interface in `services/ocr.py` so the default `RapidOCR 3.10` rule parser (`M0`) can be benchmarked and upgraded cleanly to the fine-tuned hybrid ONNX box classifier (`M2`) or compact end-to-end VLM ONNX (`M1`) described in the [fine-tuning plan](vlm_finetuning_plan.md). Every provider emits the same `schema_version = 1` draft JSON, calibrated confidence values, and optional `field_evidence` polygons — and is promoted only after passing the [ML evaluation protocol](evaluation_metrics.md).
