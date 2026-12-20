# First wireframes · Week 4

Use these sketches for the FYP1 Flask demo at a narrow browser width and as the starting point for the final Flutter screens. Test real camera and app-switching behaviour on the phone during the Flutter phase. The day is 28 Oct 2026. Follow the amounts from left to right and then down the page. [Example data](../../DESIGN_REQUIREMENTS.md)

## Phone setup and weekly dates

Show **14 weeks including holidays** with the dates before setup is confirmed. In the sample plan, week 7 is 16–22 Nov 2026. A RM7.50 meal on 16 Nov counts in that week, including when the student is away from campus. Week 8 starts 23 Nov.

## Home and purchase entry

```text
┌────────────────────────────────┐    ┌────────────────────────────────┐
│ Semester 1    Budget week 4/14 │    │ Add expense              Close │
│ 26 Oct – 1 Nov                 │    │                                │
│                                │    │ [ Take a photo               ] │
│ Available now                  │    │ [ Choose image or PDF        ] │
│ RM950.00         How it works  │    │                                │
│ Pending aid        RM2,000.00  │    │ No receipt?                    │
│                                │    │ [ Enter manually             ] │
│ Semester spending              │    │                                │
│ RM350.00 of RM1,400.00         │    │                                │
│ RM1,050.00 remaining in plan   │    │                                │
│                                │    │                                │
│ [Scan receipt] [Add manually]  │    │                                │
│ Home Expenses + Budget Funding │    │                                │
└────────────────────────────────┘    └────────────────────────────────┘
```

## Review and repeat upload

```text
┌────────────────────────────────┐    ┌────────────────────────────────┐
│ Review receipt          Draft  │    │ Already saved                  │
│ [ View original ]   Page 1/1   │    │                                │
│ Merchant    [ Campus Café    ] │    │ This file matches a purchase.  │
│ Date        [ 28 Oct 2026    ] │    │                                │
│ Category    [ Food           ] │    │ Campus Café                    │
│ Total    RM [ 28.50          ] │    │ 28 Oct 2026 · Food             │
│ Check total against receipt.   │    │ RM28.50                        │
│ Items                     Edit │    │                                │
│                                │    │ [ View saved expense         ] │
│ [ Save expense               ] │    │ [ Back to Home               ] │
│   Finish later                 │    │                                │
└────────────────────────────────┘    └────────────────────────────────┘
```

Save once to show RM921.50 available. Upload the same file to see the second screen. For a missing amount, the Total field starts blank. For a possible match across different files, show both records and a route back to review.

## Compare a repeat or edit a purchase on a phone

These are separate examples. On a phone each occupies a single screen. Stack records vertically and keep the primary action reachable with the keyboard open.

```text
Possible repeat · 28 Oct       Edit expense · Review changes

Campus Café · RM7.50           Campus Café · Food
Saved        12:15             Old amount       RM28.50
New          18:40             New amount       RM26.50
                               Balance          +RM2.00
Reason [Separate dinner]       After saving    RM923.50

[View saved expense]           [Save changes]
[Save as separate purchase]    [Back to edit]
```

The comparison assumes two verified purchase times. Without a distinct reference or time and a reason, keep the separate-save action unavailable and explain what is missing. An identical file opens the original directly. The edit example starts from RM921.50 and updates a single saved purchase.

## Funding and budget after the RM500 payment

```text
┌────────────────────────────────┐    ┌────────────────────────────────┐
│ Funding               Add aid  │    │ Semester budget       Week 4   │
│ Available now     RM1,421.50   │    │ [ Term ] [ Select week ]       │
│                                │    │                                │
│ Pending           RM1,500.00   │    │ Term spent          RM378.50   │
│ PTPTN             RM1,500.00   │    │ Plan              RM1,400.00   │
│ [ Record payment             ] │    │ Remaining         RM1,021.50   │
│                                │    │                                │
│ Received          RM1,700.00   │    │ Food                           │
│ Scholarship       RM1,200.00   │    │ RM228.50 of RM700.00           │
│ PTPTN               RM500.00   │    │ RM471.50 left   View expenses  │
│                                │    │ [ Edit allocations           ] │
└────────────────────────────────┘    └────────────────────────────────┘
```

For the secondary desktop review, put the full receipt to the left of the editable form. For desktop Budget, place the 14-week chart above the category table. The [reference folders](../../03_design_references/README.md) collect visual examples for the next pass.
