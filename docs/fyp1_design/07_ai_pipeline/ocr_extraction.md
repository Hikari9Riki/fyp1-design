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
