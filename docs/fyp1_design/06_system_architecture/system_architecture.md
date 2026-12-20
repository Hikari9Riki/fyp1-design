# Local application architecture

A laptop runs Flask on loopback and opens the UI in its browser. The mobile layout is a responsive view of this web app. Running on a separate phone would require a deployment decision. The current Android and hosted experiments are reference implementations.

| Boundary | Input | Output and responsibility |
| --- | --- | --- |
| Jinja and local JavaScript | Student actions | Render forms, keep edits and display server validation results |
| Flask routes | Multipart files, form fields or JSON | Validate requests, identify the active semester, dispatch services and return a result |
| OCR service | Validated image or PDF | Generate page evidence, parsed draft, warnings and previews locally |
| Expense service | Confirmed fields and optional document ID | Validate, check duplicate candidates and save one expense atomically |
| Funding service | Expected payment or actual disbursement | Maintain pending and received amounts, including partial receipts |
| Budget service | Selected semester and as-of date | Aggregate committed records by week and category |
| Local storage | SQLite records and private receipt files | Preserve drafts and original evidence across restarts |

## Changes to the prototype

1. Route both existing upload handlers (`project_versions/p2_rapidocr 2/app.py`) through one draft service. Remove automatic staging from the integrated upload path. Keep sample previews separate from live records.
2. Check the original file hash, run expensive processing outside a write transaction and handle concurrent uploads through the unique file hash. A concurrent request should reuse the existing draft or expense.
3. Use the same confirmation service for scanned and manual purchases. Reload totals only after commit.
4. Serve assets and OCR models locally. Test startup with the network disconnected, including a first scan in a fresh process. If an OCR dependency is missing, keep manual entry available.

[Architecture diagram and proposed layout](../TECHNICAL_DEVELOPMENT_PLAN.md#3-application-architecture) · [Database boundaries](database_design.md) · [Request contracts](api_specification.md)
