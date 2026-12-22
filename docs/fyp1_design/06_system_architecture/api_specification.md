# Local Dart application service contracts

In the standalone offline FYP1 Flutter mobile app, screens invoke typed local Dart application services directly — there is **no HTTP server, loopback port, or Flask runtime**. These contracts define every operation, typed request/result DTO, idempotency rule, and domain exception across `SemesterService`, `ReceiptScannerService`, `ExpenseLedgerService`, `FundingService`, and `BudgetService`. See the [navigation and service map](../TECHNICAL_DEVELOPMENT_PLAN.md#10-flutter-navigation-and-local-service-contracts).

| Dart service method | Request DTO fields | Success result DTO |
| --- | --- | --- |
| `SemesterService.createSemester(req)` | `name`, `startDateIso` | `SemesterDto` (`semesterId`, calculated `endDateIso`, `durationWeeks = 14`) |
| `SemesterService.saveCategories(semesterId, items)` | List of `(categoryName, plannedSen)` | Updated allocation totals |
| `ReceiptScannerService.scanFile(filePath)` | Local image/PDF path | `ScanResult` (new `draftId`, warnings, preview paths, editable fields — or existing draft / saved expense) |
| `ReceiptScannerService.discardDraft(receiptId)` | `receiptId` | Removed unconfirmed draft & unreferenced file |
| `ExpenseLedgerService.confirmReceipt(req)` | `requestId`, `receiptId`, `expectedRevision`, reviewed fields, optional line items | `SavedExpenseDto` (`transactionId`, `semesterId`) |
| `ExpenseLedgerService.createManualExpense(req)` | `requestId`, same required purchase fields | `SavedExpenseDto` (`transactionId`, `entrySource = 'manual'`) |
| `ExpenseLedgerService.editExpense(req)` | `requestId`, `transactionId`, `expectedRevision`, corrected fields, optional match resolution | `SavedExpenseDto` (same `transactionId`, incremented `revision`, refreshed summaries) |
| `ExpenseLedgerService.queryExpenses(filter)` | `semesterId`, optional `weekNumber`, optional `categoryId` | Filtered confirmed expense rows + drafts list |
| `FundingService.createFunding(req)` | `requestId`, `semesterId`, `sourceType`, `sourceName`, `amountSen`, `status`, dates | `FundingDto` (`fundingId`) |
| `FundingService.receivePayment(req)` | `requestId`, `fundingId`, `amountReceivedSen`, `receivedDateIso` | Updated received amount & remaining pending amount |
| `BudgetService.loadDashboard(semesterId, {weekNumber})` | `semesterId`, optional `weekNumber` / `asOfDateIso` | `DashboardSnapshot` (available funds, pending aid, plan, Donut slices, weekly & category totals) |
| `SemesterService.closeSemester(req)` | `requestId`, `semesterId`, `successorName`, `successorStartDateIso` | Closed term summary & successor term with opening rollover |

### Example manual entry DTO payload

```json
{
  "requestId": "demo-lunch-001",
  "semesterId": 1,
  "categoryId": 3,
  "merchantName": "Campus Café",
  "transactionDateIso": "2026-10-28",
  "totalSen": 2850
}
```

The service derives `entrySource` and SHA-256 duplicate keys internally. An exact retry with the same `requestId` returns the existing saved result. For a different request with matching details, throw `DuplicateConflictException` and keep the form intact.

```json
{
  "code": "possible_duplicate",
  "match": "merchant_date_amount",
  "existingTransactionId": 42,
  "message": "A RM28.50 purchase at Campus Café is already recorded for 28 Oct 2026."
}
```

For either creation or correction, a distinct-purchase override must specify the matching record, a verified distinct purchase time or reference, and a reason. Recheck all candidates inside `db.transaction(...)` before commit. An unchanged file link on an edited record belongs to that record; the same file hash can never support a second expense.

### Typed domain exceptions and error codes

| Dart exception | `code` | Trigger |
| --- | --- | --- |
| `DuplicateConflictException` | `possible_duplicate` / `exact_file_duplicate` | Exact file hash or matching merchant/date/amount/invoice |
| `StaleRevisionException` | `stale_revision` | Editing with an outdated `expectedRevision` or closed term |
| `ValidationException` | `validation_error` | Invalid amount, date outside semester, blank merchant, cross-semester category; carries `fieldErrors` map |
| `OversizeDocumentException` | `oversize_document` | File `> 16 MiB`, `> 25 MP`, or `> 5` PDF pages |
| `OcrUnavailableException` | `ocr_unavailable` | Missing/corrupt ONNX or OCR asset; UI routes cleanly to manual entry |

Keep internal app-private filesystem paths inside the data layer and pass preview descriptors by `receiptId` and `pageIndex`.
