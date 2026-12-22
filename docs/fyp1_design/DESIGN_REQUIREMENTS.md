# FYP1 design requirements

FYP1 targets an IIUM student using an Android smartphone between classes and is delivered directly as a **100% standalone offline Flutter mobile application** (physical phone or Android emulator, with no laptop server required). Design compact phone portrait (`360–430 dp`) first and adapt cleanly to split-screen and tablet widths (`>= 600 dp`), where receipt evidence and form fields sit side by side.

Design mobile screens first. Prioritize one-handed entry, readable totals, a camera or file picker, and recovery after switching apps. A larger screen can put evidence and form fields side by side.

The progress report (`docs/current_progress/FYP 1.pdf`, p. 21) defines the five required features. The navigation, screen layout, labels and example data below are proposed starting points for wireframes. Visual references can guide the final typography, colours and layout.

## Main journeys

| Student goal | Steps | Visible result |
| --- | --- | --- |
| Set up a term | Create semester → choose start date → allocate categories → add funding | Dashboard shows the correct week, available funds and expected aid |
| Log a receipt | Scan → compare with original → correct details → choose category → save | One expense appears in history and changes both the category and weekly totals |
| Record a stall purchase | Manual entry → enter stall, date, amount and category → save | A manual expense appears in the same history |
| Check a duplicate | Compare details → open existing expense or verify a separate purchase | Ordinary save stays blocked. A confirmed distinct reference or time and a reason allow a separate purchase. |
| Correct a saved expense | Expenses → open purchase → Edit → review changes → Save changes | One updated purchase recalculates the affected weeks, categories and balance. Closed terms are read-only. |
| Receive PTPTN | Open pending entry → enter amount and date received → confirm | Available funds increase by the amount received. Any outstanding amount stays pending. |
| Review the term | Select a week or category → inspect its expenses → return to budget | The selected period and category stay visible |

## Screens to design

Use **Dashboard**, **Expenses**, **Funding** and **Semester budget** as the main navigation. Make **Scan receipt** and **Add manually** easy to reach from both Dashboard and Expenses. Open review from a scan or saved draft. Keep duplicate handling in the context of the expense.

| Screen | What the student needs to see and do | States to sketch |
| --- | --- | --- |
| Semester setup | Enter a name and start date. Show the calculated end date, 14 continuous weeks including holidays, opening rollover and editable category allocations. | First launch, overlapping dates, no categories, plan above received funds |
| Dashboard | Show a compact Balance hero (`RM950.00` available, `Pending` pill, `[Scan]` and `[Manual]`), a **Spending Donut Chart** (max 5 categories + *Other*, centre total, interactive category icon chips), remaining plan bar and icon-badged recent list. Explain how balance adds up in a bottom sheet. | Empty term, active term, negative funds, draft awaiting review |
| Scan receipt | Choose JPG, PNG or PDF. Show the selected file and local processing progress. Offer a camera action when available. | Processing, unsupported file, unreadable page, blurred image, retry or enter manually |
| Receipt review | Compare the source image with editable fields. Correct merchant, date, items, adjustments and total. Choose a category. Save, resume later or discard. | Clean scan, missing total, conflicting subtotal, incomplete items, duplicate |
| Manual entry | Require merchant or description, date, category and positive amount. Allow an optional reference or note. | No receipt, invalid amount, date outside semester, suspected duplicate |
| Expenses | List saved purchases with date, merchant, category, amount and entry method. Filter by week or category. Open a saved record and its receipt if available. | No matches, saved expense, manual record, separate draft list |
| Funding | Show pending and received totals separately. Add source, amount, expected date and status. Record the actual receipt date and amount when money arrives. | Pending, partially received, received, repeated confirmation |
| Semester budget | Compare planned, spent and remaining amounts for each category. Show all 14 weeks, drill into expenses and preview rollover before closing the term. | Current week, future weeks, overspent category, positive rollover, shortfall |

## Receipt review interaction

1. On a phone, keep **View original** beside the amount. Preserve edits, zoom, page and scroll position while comparing the source. On wide screens keep the receipt beside the form.
2. Put merchant, date, category and total first. Show item details below. Let the student add, edit or remove rows. Keep raw OCR text available under details.
3. Show a specific message next to each questionable field. For a missing total, use “Enter the total printed on the receipt.” Keep the field empty until entered.
4. Recalculate after edits. For an item mismatch, show both values and their difference. If item detail is incomplete, offer a total-only entry with an explicit confirmation of the printed total.
5. **Save expense** submits the reviewed values. Until confirmation succeeds, the draft contributes RM0.00 to spending. Preserve edits when a save fails.
6. An identical file opens its existing expense or draft. For a possible match, stack both purchase summaries and highlight the differences. **Save as separate purchase** requires a verified distinct reference or time and a reason. An unresolved match stays out of spending.

## Example data for a connected prototype

Use this fictional example across the screens. The semester starts on 5 October 2026 and ends on 10 January 2027. The student opens the dashboard on 28 October, in week 4. The opening rollover is RM100.00, received scholarship RM1,200.00 and pending PTPTN RM2,000.00. The semester plan is RM1,400.00, including RM700.00 for food.

| Action | Available funds | Pending aid | Total spent | Food remaining |
| --- | ---: | ---: | ---: | ---: |
| Open dashboard with RM200.00 spent on food and RM150.00 elsewhere | RM950.00 | RM2,000.00 | RM350.00 | RM500.00 |
| Review a RM28.50 food receipt | RM950.00 | RM2,000.00 | RM350.00 | RM500.00 |
| Save the receipt | RM921.50 | RM2,000.00 | RM378.50 | RM471.50 |
| Upload the same file again | RM921.50 | RM2,000.00 | RM378.50 | RM471.50 |
| Receive RM500.00 of the pending PTPTN | RM1,421.50 | RM1,500.00 | RM378.50 | RM471.50 |

**Available funds** equals opening rollover plus received aid minus confirmed spending. **Budget remaining** equals planned spending minus confirmed spending. After the receipt is saved, the budget remaining is RM1,021.50. Keep both labels visible wherever the amounts appear together.

## Design review checklist

- [ ] A first-time student can start a semester and record a purchase without a receipt.
- [ ] Every money field uses RM and two decimal places. Dates include an unambiguous month name in read-only views.
- [ ] Student screens use concise consumer wording — zero CLI commands, library names, revision numbers, raw blur floats or developer banners.
- [ ] Home displays a Spending Donut Chart (max 5 categories + *Other*, centre KPI, tap/keyboard-accessible category icon chips) paired with limit bars on Budget.
- [ ] Mobile layout uses a Flutter `SafeArea` + `Scaffold` single-scroll viewport with platform physics, horizontal `ListView`/`ChoiceChip` week and category strips preserving `ScrollController` offset across filter taps, and `showModalBottomSheet` sheets respecting `MediaQuery.disableAnimationsOf(context)`.
- [ ] A student can identify which receipt field needs attention and see the original while correcting it.
- [ ] Pending, received, duplicate and overspent states have text labels. Colour is an additional cue.
- [ ] Keyboard users can reach each control, see focus and return to the affected field after an error.
- [ ] Chart values are available as text or a table, including the selected week and category.
- [ ] The app can load its UI and process a receipt offline after setup. A failed scan still offers manual entry.
- [ ] Wireframes cover the main dashboard, upload and review, funding tracker and semester budget requested in report §3.6.
