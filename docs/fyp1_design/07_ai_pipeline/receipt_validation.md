# Review and duplicate decisions

### Amount checks

Sum net line totals. Apply document-level discounts once with a negative sign, then applicable service charges, exclusive tax and signed rounding. Compare with the printed total. Check subtotal separately and compare cash tendered minus change when cash payment is clear.

A misread total, missing field or disagreeing subtotal produces a field-level warning. A missing optional registration number can remain blank. Require a merchant or description, valid term date, category and positive total. Where details are incomplete, let the student explicitly confirm a total-only entry. Recalculate in the Dart domain service before saving edits to SQLite.

### Duplicate decisions

| Evidence | Result |
| --- | --- |
| Identical original file linked to a confirmed expense | Open the saved purchase and block a second debit |
| Identical original file linked to a draft | Resume that draft |
| Same confirmed merchant, date, amount and currency across input methods | Show the existing candidate and block ordinary save |
| Same invoice under the same normalized merchant | Compare both records, even if OCR misread the total |
| Same invoice number from different merchants | Check other evidence independently |
| Same request ID with the same reviewed purchase | Return the original success |

Use the [transaction fingerprint algorithm](../TECHNICAL_DEVELOPMENT_PLAN.md#6-feature-3--duplicate-detection) after corrections. A matching fingerprint is a review candidate. Allow a separate purchase only with a verified distinct reference or time and a recorded reason. Compare against every candidate, excluding the edited record itself. Reusing the same evidence cannot create another purchase. Keep the base fingerprint searchable. Run the final lookup and insert in one SQLite transaction.

[Review screens](../05_user_experience/wireframes/README.md) · [Regression cases](../08_testing/test_cases.md)
