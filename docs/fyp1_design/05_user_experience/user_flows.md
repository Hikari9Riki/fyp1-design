# Student journeys

## Log a purchase

```mermaid
flowchart TD
  A[Add expense] --> B{Receipt available?}
  B -->|No| C[Manual entry]
  B -->|Yes| D[Upload or take photo]
  D --> E{Exact file found?}
  E -->|Confirmed| F[View saved expense]
  E -->|Draft| H[Review and correct]
  E -->|New file| G[Read locally and create draft]
  G --> H
  G -->|Unreadable| I[Retry or type details]
  I --> D
  I --> C
  H --> J[Save expense]
  C --> J
  J --> K{Valid and distinct?}
  K -->|Invalid| L[Focus affected field and preserve edits]
  K -->|Possible duplicate| M[Compare with existing expense]
  M --> F
  M -->|Return to draft| N[Check reference or time]
  N --> J
  K -->|Yes| O[Commit once and refresh totals]
```

A genuine second purchase with matching details needs independent evidence and a recorded reason under the approved exception policy. A repeat of the same file always opens the existing record.

## Edit a saved expense

1. Open Expenses and select a purchase. Offer **Edit expense** for an open term. Explain why a closed term is read-only.
2. Change merchant, date, reference, amount, category or item details. Keep the original receipt available. Recalculate the review checks. Cancel leaves the saved version intact.
3. Review only the changed fields and balance impact. Check duplicate candidates again, excluding the current ID. If another purchase matches, apply the same evidence rule as for a new expense.
4. Choose **Save changes**. Refresh the existing detail and affected summaries. On conflict keep the attempted edits visible and offer to reload the latest saved version.

## Receive aid

1. Open Funding and select the pending RM2,000 PTPTN entry.
2. Choose **Record payment**, enter RM500 and the date received.
3. Preview RM500 received and RM1,500 pending. Cancel returns to the original entry.
4. Confirm once. Show the updated available balance and both portions. Repeat requests resolve to the original payment.

## Close a semester

Open Budget → check final spending and received aid → preview the next term and opening funds → confirm. A positive balance carries once. A shortfall stays visible for review. Pending funding needs a separate decision. A failed close leaves the original term open.

[Walk through the wireframes](wireframes/README.md)
