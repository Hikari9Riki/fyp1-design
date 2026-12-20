# Local application architecture

## FYP1 Flask web prototype

The immediate deliverable is a working web demonstration of the five agreed features. On the demo laptop, the browser connects to Flask on loopback. Python handles image processing, validation and accounting. SQLite and receipt files stay on that laptop. Begin with the compact layout and expand it for side-by-side review.

Use a local JPG, PNG or PDF for the demo. A webcam is optional. When access is denied, keep file upload and manual entry available. Verify the installed prototype with the Internet disconnected.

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

## Standalone Flutter application

The final app runs on the student's phone. Flutter screens call local Dart services. Receipt processing and data storage run on the same device. The student can log a meal, review an earlier expense and check the budget while the laptop is off and the phone is offline.

| Responsibility | FYP1 implementation | Final app design |
| --- | --- | --- |
| Interaction | Responsive Jinja templates and JavaScript | Flutter screens and reusable widgets for the same tasks |
| Input | Local file upload, optional webcam and manual form | Phone camera, gallery, document picker and manual entry |
| Extraction | OpenCV and RapidOCR with ONNX Runtime on the laptop | On-device receipt service. Validate the model, PDF rendering and runtime on target devices before selecting bindings. |
| Business rules | Python services behind Flask routes | Local Dart services for the same validation, duplicate decisions and balance calculations |
| Persistence | SQLite database and receipt directory on the laptop | Proposed on-device SQLite database and app-private files, including drafts and original evidence |
| Verification | Flask test client and browser walkthrough | Dart rule tests, widget tests and physical-device offline tests |

### Implementation handoff

1. Preserve sample inputs, reviewed receipt JSON, integer-sen amounts, dates, duplicate cases and expected balances. Reuse these as test fixtures. Keep student records on their original device.
2. Rebuild the screens in Flutter. Map Flask operations to local service calls. For example, confirming a draft calls a local expense service that validates the corrected fields and updates the device database atomically.
3. Verify one shared case in both builds. Start with RM950.00, save RM28.50, re-import the file and correct the original amount to RM26.50. Expect RM921.50 after the first save, RM921.50 after the repeat and RM923.50 after the correction, with one expense throughout.
4. Compare OCR and accounting separately. Feed both implementations the same corrected values to check ledger parity. Use labelled images to measure recognition quality, latency and memory on each device.
5. Run the [standalone test](../08_testing/test_cases.md#flutter-device-verification) after installation with no network connection and no running Flask process.

The selected framework is Flutter. Target operating systems, mobile OCR bindings and device performance thresholds remain implementation choices.

[Architecture diagram and proposed layout](../TECHNICAL_DEVELOPMENT_PLAN.md#3-application-architecture) · [Database boundaries](database_design.md) · [Request contracts](api_specification.md)
