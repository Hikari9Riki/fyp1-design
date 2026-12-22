# Integrated test cases

Case IDs match [technical plan §12.1](../TECHNICAL_DEVELOPMENT_PLAN.md#121-functional-acceptance-tests). The default [fixture](../DESIGN_REQUIREMENTS.md) starts with RM950 available and RM2,000 pending. Reset it between independent cases.

| ID | Input or action | Expected observation |
| --- | --- | --- |
| F1 | Upload a clear JPG and a PNG in separate runs | Each opens a draft. Spending stays at RM350. |
| F2 | Upload a two-page PDF with one final receipt total | Ordered pages, one draft and one final total |
| F3 | Send damaged content or a file over the cap | Recoverable error, no confirmed expense |
| F4 | Use a blurred receipt with a missing amount | Retake offered, total blank, correction possible |
| F5 | Correct the date and set Food to RM28.50, then confirm | Available RM921.50, Food remaining RM471.50, hash uses corrected values |
| F6 | Confirm input 10, then upload input 12 | Existing expense opens. One associated document and expense. |
| F7 | Retake the same purchase or enter its reviewed fields manually | Matching transaction is flagged across input methods |
| F8 | Two RM7.50 meals from the same stall on one day, with separate references | Show both references and require explicit resolution of the match |
| F9 | Double-tap save or retry after an interrupted call | One expense, one debit and a recoverable saved result |
| F10 | Add RM500 expected aid | Pending rises to RM2,500. Available stays RM950. |
| F11 | Receive the original RM2,000 twice with one request ID | Available RM2,950 and pending RM0 after the retry |
| F12 | Receive RM500 against RM2,000 pending, then retry | Available RM1,450, pending RM1,500 and one payment |
| F13 | Try 4 and 5 Oct 2026, 10 and 11 Jan 2027 | Only 5 Oct and 10 Jan accepted in this term, in weeks 1 and 14 |
| F14 | Save a RM7.50 manual lunch | Available RM942.50. No receipt required. |
| F15 | Spend RM1,000 on Food | Show RM50 cash shortfall and RM500 over the Food plan |
| F16 | Close a term with RM100 left, then retry | One successor with RM100 opening funds |
| F17 | Force-close and relaunch the Flutter app after saving a draft and a separate expense | Draft, expense, funding and category data persist in SQLite |
| F18 | Cold-start the installed Flutter app on a smartphone in airplane mode | Bundled UI, offline OCR/ONNX models and SQLite work locally. Import an image and a PDF, confirm a purchase and reopen the balance after restart. |

### Holiday, correction and platform cases

Use the term starting 5 Oct 2026 and ending 10 Jan 2027. Run each case independently.

| ID | Input or action | Expected observation |
| --- | --- | --- |
| F19 | Add a RM7.50 expense on 16 Nov during the break, then inspect 23 Nov | Week 7 contains the expense once, 23 Nov starts week 8, and the end date stays 10 Jan. |
| F20 | Save RM28.50 against RM950, change it to RM26.50 and retry | RM921.50 becomes RM923.50. One expense and its original evidence remain. |
| F21 | Move a RM10 Food expense from 28 Oct to Transport on 16 Nov, then try a stale edit and a closed-term edit | Week 4 Food drops RM10. Week 7 Transport gains RM10. Total spending is unchanged. Both invalid edits leave the record intact. |
| F22 | Compare two RM7.50 meals at the same merchant and date. Attempt a copy, a genuine later meal and an edit matching another purchase | An identical upload reopens the first. A verified time or reference and reason allow the second. Both total RM15.00. Unresolved matches block save. |
| F23 | **FYP1** · Complete the five journeys on a physical smartphone in airplane mode with the laptop off | Verify on-device extraction, correction, duplicate handling, aid, budget and persistence after relaunch. |
| F24 | **FYP1** · Adaptive Flutter layout & lifecycle resilience (`360 dp` phone, `>= 600 dp` split-screen/tablet, `200%` font scale, camera permission denied, app background/resume mid-review) | Draft edits, zoom and page survive rotation/resize and app switching. Gallery/PDF and manual entry succeed when camera permission is denied. Confirmed totals agree across widths. |

### Flutter device verification

**F23 and F24 are mandatory FYP1 release gates.** After installing the release APK on the physical smartphone, turn off any laptop and enable airplane mode (Wi-Fi and mobile data off). Launch the app from a force-stopped state. Capture or import a local receipt, deny the camera permission on a second attempt to confirm gallery/PDF/manual fallback, resume a draft after switching apps, verify a duplicate and correct a saved amount. Record aid, inspect the dated budget and verify smooth in-place Expenses pill filtering. Force-close and reopen the app to verify records and receipt originals survive.

### Failure and concurrency checks

- Simulate a failed write between receipt update and expense insert. Reopen the draft and verify no debit.
- Submit an expense with a category from another semester. The Dart service throws `ValidationException` and preserves entered fields.
- Try to receive RM1,500 twice against RM2,000 pending with two different request IDs. At most RM2,000 can be received. The stale submission must show the remainder.
- Restore a backup to an empty directory. Open a saved expense and its original receipt, then compare the semester totals.
