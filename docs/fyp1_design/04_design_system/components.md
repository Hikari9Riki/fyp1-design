# Reusable interface components

Use the same names and states in wireframes, templates and tests. Keep one primary action per task. Start with a 10 px radius for controls, 14 px for grouped panels, a thin neutral divider and a single outline icon family packaged locally.

| Component | Required content | Interaction and edge cases |
| --- | --- | --- |
| Semester selector | Term name, week and date range | Changing terms refreshes all totals and clears incompatible filters. Closed terms show a read-only label. |
| Balance summary | Available now, pending aid, budget remaining | Expand the calculation. Explain a negative amount as a shortfall. |
| Expense row | Merchant, category, date, amount and entry method | Open details on tap or Enter. Restore filter and focus on return. |
| Money field | Label, RM prefix, value and error slot | Request a decimal keyboard. Preserve input after a rejected submission. |
| Receipt viewer | Original, enhanced view, page, zoom | Preserve page and zoom while correcting fields. Offer the original whenever a crop is used. |
| Review warning | Field name, reason and recovery action | Link directly to the field. Keep optional metadata separate from blocking errors. |
| Duplicate prompt | Existing and draft purchase values, reason for match | Default to viewing the existing entry. Return to the draft without losing changes. |
| Funding row | Source, amount, dated status and action | A partial payment shows the received amount and outstanding remainder. |
| Category comparison | Spent, planned, remaining and week filter | Label amounts in text. Open contributing expenses. Include categories with zero spend. |
| Confirmation dialog | Consequence, amount if relevant, cancel and confirm | Use for closing a term or discarding edits. Return focus to the opener on cancel. |

Use specific action labels such as **Save expense**, **Record payment** and **Close semester**. A busy button retains its width and names the pending action. Keep server errors visible until corrected.
