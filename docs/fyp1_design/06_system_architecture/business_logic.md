# Ledger and budget rules

Calculate in integer sen. Convert once at the form boundary and format RM to two decimal places for display. Use Malaysian local calendar dates for spending and semester assignment.

| Event | Available funds | Category spending | Pending aid |
| --- | --- | --- | --- |
| Save or edit a draft | No change | No change | No change |
| Confirm a new purchase of X | Decrease by X | Increase by X | No change |
| Edit a saved expense from X to Y | Change by X − Y | Remove X from the old week and category, then add Y to the new ones | No change |
| Retry the same successful save | No change | No change | No change |
| Add expected aid of X | No change | No change | Increase by X |
| Receive X from existing pending aid | Increase by X | No change | Decrease by X |
| Change category allocation | No change | No change | No change |

### Amounts and dates

- Available funds equal opening rollover plus aid received through the selected date minus confirmed expenses through that date. Pending aid is separate.
- Remaining plan equals total allocations minus confirmed spending. A category can be over plan even if cash is positive.
- Holidays and mid-semester breaks count like any other date. Neither pauses the budget nor extends its end date. Show **Budget week** and its dates, even if teaching weeks differ.
- Day zero is the semester start. Divide the elapsed whole days by seven, round down and add one. Reject a date before day zero or after day 97.
- Divide each category plan by 14 in whole sen. Distribute leftover sen to the earliest weeks. For RM100.00, weeks 1–4 receive RM7.15 each and weeks 5–14 receive RM7.14 each.
- For partial payments, the proposed rule requires a positive amount at most equal to the current pending remainder. Reject a stale or excessive payment and redisplay the outstanding amount.
- For rollover, the proposed rule closes the term with the verified final balance. Transfer positive funds once. Display a negative result as a shortfall requiring review. Keep later changes to closed records under an explicit correction procedure.

[Worked example](../DESIGN_REQUIREMENTS.md) · [Duplicate rules](../07_ai_pipeline/receipt_validation.md)
