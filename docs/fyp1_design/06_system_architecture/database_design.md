# SQLite implementation notes

The report ERD (`docs/current_progress/FYP 1.pdf`, p. 27) defines five core entities. Use the [proposed initial SQL](../TECHNICAL_DEVELOPMENT_PLAN.md#71-proposed-initial-sql-migration) (`migrations/001_initial_schema.sql`) for on-device **`sqflite`** SQLite 3. Store all money as 64-bit Dart `int` (`*_sen`) and keep original receipt files inside app-private storage (`getApplicationDocumentsDirectory()/receipts/`).

| Table | Integrity rule | Failure to test |
| --- | --- | --- |
| semester | One 98-day interval per term, one successor per closed term | Overlap or a repeated close |
| budget_category | Unique category per semester, nonnegative allocation | Expense references another term's category |
| funding_aid | Positive amount, pending or received, date consistent with state | Receipt of the same payment twice |
| receipt_document | Unique original-file hash, raw OCR separated from reviewed data | Same file imported concurrently or twice |
| expense_transaction | Positive total, one expense per linked receipt, unique request and confirmed identity | Rapid double-tap or retried save races for one purchase |

## Before implementing the migration

- Enable `PRAGMA foreign_keys = ON` inside `sqflite` `onConfigure`. Check canonical calendar dates and nonblank names in pure Dart domain services. Reject a correction that would place an expense outside its selected term.
- Add a unique funding operation ID for new payments and a link from a partial payment to the original expected aid. In a single `db.transaction(...)`, check the operation ID, read the outstanding amount, create the received portion and reduce the pending amount. A full receipt can transition the pending row directly.
- For a repeated request ID, compare the submitted fields with the stored result. Return the saved result for an exact retry. Conflicting reuse requires a new review.
- Store a draft revision so edits resumed after app backgrounding or multi-screen navigation never suffer stale overwrites. Return `StaleRevisionException` on conflict and avoid overwriting a confirmed document with an earlier draft.
- For expense edits, keep the original transaction ID and document link. Include a revision number, guard the update by ID and expected revision, and reject closed terms. Keep the original file hash and raw OCR intact. Update reviewed data and keys atomically. Record each edit request ID, payload identity and result for retries. The original creation request ID remains attached to the expense.
- Back up the SQLite database and associated app-private receipt originals together as a local `.zip` archive. Test restoration against a clean app data directory. Keep legacy experiments separate and require student review before counting any imported scan.

Use aggregate queries per table before combining semester totals. Two expenses joined directly with three funding rows would produce six rows and inflate sums.
