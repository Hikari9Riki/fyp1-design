# SQLite implementation notes

The report ERD (`docs/current_progress/FYP 1.pdf`, p. 27) defines five core entities. Use the [proposed initial SQL](../TECHNICAL_DEVELOPMENT_PLAN.md#71-proposed-initial-sql-migration) as the starting point for the first migration. This design stores amounts as integer sen and keeps original files under a private application directory.

| Table | Integrity rule | Failure to test |
| --- | --- | --- |
| semester | One 98-day interval per term, one successor per closed term | Overlap or a repeated close |
| budget_category | Unique category per semester, nonnegative allocation | Expense references another term's category |
| funding_aid | Positive amount, pending or received, date consistent with state | Receipt of the same payment twice |
| receipt_document | Unique original-file hash, raw OCR separated from reviewed data | Same file uploaded in two windows |
| expense_transaction | Positive total, one expense per linked receipt, unique request and confirmed identity | Two saves race for one purchase |

## Before implementing the migration

- Enable SQLite foreign keys per connection. Check canonical calendar dates and nonblank names in the service. Reject a correction that would place an expense outside its selected term.
- Add a unique funding operation ID for new payments and a link from a partial payment to the original expected aid. The initial SQL in the plan lacks these fields. In a single write transaction, check the operation ID, read the outstanding amount, create the received portion and reduce the pending amount. A full receipt can transition the pending row directly.
- For a repeated request ID, compare the submitted fields with the stored result. Return the saved result for an exact retry. Conflicting reuse requires a new review.
- Store a draft revision if edits can be resumed in multiple tabs. Return a conflict on stale writes. Avoid overwriting a confirmed document with an earlier draft.
- For expense edits, keep the original transaction ID and document link. Include a revision number, guard the update by ID and expected revision, and reject closed terms. Keep the original file hash and raw OCR intact. Update reviewed data and keys atomically. Record each edit request ID, payload identity and result for retries. The original creation request ID remains attached to the expense.
- Back up the database and associated originals together. Test restoration against a temporary directory. Keep the old staging database separate and require review before counting any imported scan.

Use aggregate queries per table before combining semester totals. Two expenses joined directly with three funding rows would produce six rows and inflate sums.
