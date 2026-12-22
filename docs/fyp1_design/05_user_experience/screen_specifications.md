# Screen specifications

Use the [screen requirements and sample amounts](../DESIGN_REQUIREMENTS.md) for the fields and financial example. This table connects each Flutter screen to its route, local Dart service call and next state.

| Screen | Flutter route | Local Dart service | Main action | Recovery |
| --- | --- | --- | --- | --- |
| Home | `/home` | `BudgetService.loadDashboard` | Start setup or open Add | Show a setup action when there is no semester |
| Setup | `/semesters` | `SemesterService.createSemester` | Confirm dates and continue to categories | Identify a conflicting semester and preserve the name |
| Scan | `/scan` | `ReceiptScannerService.scanFile` | Capture camera / pick JPG, PNG or PDF | Retry, pick from gallery (on camera denial), or switch to manual entry |
| Review | `/review/:receiptId` | `ExpenseLedgerService.confirmReceipt` | Edit and confirm | Restore draft, show source page in `InteractiveViewer`, focus missing fields |
| Duplicate | Confirm/edit conflict | `DuplicateConflictException` | View existing record or verify a distinct purchase | Return to the form with values intact |
| Manual | `/manual` | `ExpenseLedgerService.createManualExpense` | Save a dated and categorized expense | Keep typed values and explain invalid fields |
| Expenses | `/expenses` | `ExpenseLedgerService.queryExpenses` | Open saved record or resume a draft | Clear filters when no matching purchases appear |
| Edit expense | `/expenses/:id/edit` | `ExpenseLedgerService.editExpense` | Review the difference and update the same purchase | Preserve unsaved edits after a stale revision or possible match |
| Funding | `/funding` | `FundingService.createFunding` / `receivePayment` | Add aid or record full/partial payment | Explain an invalid date or amount before resubmission |
| Budget | `/budget` | `BudgetService.loadDashboard` | Browse weekly detail or edit allocations | Display zero-spend rows and an explicit shortfall |
| Close term | `/semesters/:id/close` | `SemesterService.closeSemester` | Preview and confirm rollover | Reopen the existing summary on a repeated request |

## FYP1 mobile device demonstration

Run the installed **standalone offline Flutter app directly on a physical Android smartphone in airplane mode** (with any laptop switched off). Demonstrate all five journeys using camera capture, local gallery/PDF files, and manual entry — then check split-screen / tablet width adaptation (`>= 600 dp`) and camera permission denial fallback (`F23`, `F24`).

## Native Flutter lifecycle and adaptive shell (v5)

Use a `Scaffold` + `SafeArea` single-scroll viewport on phones (`< 600 dp`) with platform scroll physics and persistent horizontal `ListView` week/category `ChoiceChip` strips. On Expenses, tapping week or category chips updates `ExpensesFilterState`, the filtered total and the `AnimatedSwitcher` (`150 ms`) expense rows **in place** while keeping the header and horizontal `ScrollController` strips mounted — zero route push/reload and zero reset back to `All weeks`. Place secondary choices (`+` Add, `How it adds up`, `Mark received`, mobile `View original`) inside `showModalBottomSheet` sheets. On foldables/split-screen (`600–839 dp`) sit Balance beside the Spending Donut. On expanded tablets (`>= 840 dp`) keep the persistent `NavigationRail`, bento Home dashboard, 14-week chart above category limit cards, and two-pane receipt review (`Original` beside the form). Preserve draft edits, page, zoom and focus across rotation, resizing and app backgrounding/resuming.

[Local service contracts](../06_system_architecture/api_specification.md) · [Component states](../04_design_system/components.md)
