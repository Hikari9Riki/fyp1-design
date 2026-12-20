# Screen specifications

Use the [screen requirements and sample amounts](../DESIGN_REQUIREMENTS.md) for the fields and financial example. This table connects each screen to a proposed web route and the next state.

| Screen | Route | Main action | Recovery |
| --- | --- | --- | --- |
| Home | `GET /dashboard` | Start setup or open Add | Show a setup action when there is no semester |
| Setup | `POST /semesters` | Confirm dates and continue to categories | Identify a conflicting semester and preserve the name |
| Scan | `POST /receipts/scan` | Open the returned draft | Retry or switch to manual entry |
| Review | `GET /receipts/<id>/review` | Edit and confirm | Restore draft, show source page and focus missing fields |
| Duplicate | Confirmation response | Open matching expense | Return to the reviewed form with values intact |
| Manual | `POST /expenses/manual` | Save a dated and categorized expense | Keep typed values and explain invalid fields |
| Expenses | `GET /expenses` | Open saved record or resume a draft | Clear filters when no matching purchases appear |
| Funding | `GET /funding` | Add aid or record a payment | Explain an invalid date or amount before resubmission |
| Budget | `GET /dashboard?semester_id=<id>` | Browse weekly detail or edit allocations | Display zero-spend rows and an explicit shortfall |
| Close term | `POST /semesters/<id>/close` | Preview and confirm rollover | Reopen the existing summary on a repeated request |

## Responsive review

On a wide screen, use a left preview pane and right form. On a narrow screen, keep the total and **View original** in reach. Restore focus, edits, page and zoom after comparison. If the on-screen keyboard covers Save, scroll the active field into view.

[API details](../06_system_architecture/api_specification.md) · [Component states](../04_design_system/components.md)
