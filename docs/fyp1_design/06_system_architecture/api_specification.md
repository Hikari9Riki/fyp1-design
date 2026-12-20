# Proposed Flask request contracts

These HTTP routes belong to the FYP1 web prototype. In the standalone Flutter app, local services perform the equivalent operations on the phone. Preserve the data meanings and validation outcomes when moving to Dart.

These are integration targets. The current prototype routes (`project_versions/p2_rapidocr 2/app.py`) expose scan processing, samples and staging history. The [full route list](../TECHNICAL_DEVELOPMENT_PLAN.md#10-web-routes-and-screen-integration) includes the proposed HTML views.

| Request | Expected input | Success |
| --- | --- | --- |
| POST /semesters | Name, start date | Semester ID, calculated end date and week count |
| POST /semesters/{id}/categories | Category names and planned sen | Updated allocation totals |
| POST /receipts/scan | Multipart file | New draft ID, warnings, preview and editable fields, or an existing draft or saved expense |
| POST /receipts/{id}/confirm | Request ID, revision, reviewed fields and optional line items | Saved transaction ID and selected semester |
| POST /expenses/manual | Request ID and the same required purchase fields | Saved manual transaction ID |
| POST /expenses/{id}/edit | Request ID, expected revision, corrected purchase and any match resolution | Same transaction ID, next revision and refreshed summaries |
| POST /funding | Request ID, semester, source, amount, status and applicable dates | Funding record ID |
| POST /funding/{id}/receive | Request ID, amount received and actual date | Received amount and outstanding remainder |
| GET /dashboard?semester_id=1 | Selected term, optional week | Available funds, pending aid, plan and spending by week and category |
| POST /semesters/{id}/close | Request ID, successor name and start date | Closed term and next term with opening balance |

### Example manual entry

```json
{
  "request_id": "demo-lunch-001",
  "semester_id": 1,
  "category_id": 3,
  "merchant_name": "Campus Café",
  "transaction_date": "2026-10-28",
  "total_sen": 2850
}
```

The backend derives entry source and duplicate keys. An exact retry returns the existing result. For a different request with matching details, show the existing purchase and keep the form intact.

```json
{
  "code": "possible_duplicate",
  "match": "merchant_date_amount",
  "existing_transaction_id": 42,
  "message": "A RM28.50 purchase at Campus Café is already recorded for 28 Oct 2026."
}
```

For either creation or correction, an exception must specify the matching record, a verified distinct purchase time or reference, and a reason. Recheck all candidates before commit. An unchanged file link on the edited record belongs to that record. The same file cannot support a second expense.

Use 409 for a duplicate or stale revision, 422 for invalid fields, 413 for an oversized request and 503 when the OCR engine is unavailable. Include field errors by field name so the UI can restore focus. Give file previews a local document ID and page number. Keep filesystem paths internal.
