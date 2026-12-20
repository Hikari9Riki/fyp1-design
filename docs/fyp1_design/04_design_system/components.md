# Reusable interface components

Use the same names and states in wireframes, templates and tests. Keep one primary action per task. Use a `12 px` radius for controls, `16 px` for cards, `20 px` top corners for bottom sheets, a soft surface shadow and a single locally packaged outline icon family.

| Component | Required content | Interaction and edge cases |
| --- | --- | --- |
| Semester pill | Short term name + current week (`Week 4`) | Tap to switch terms or open Setup. Closed terms display a `Closed` badge. |
| Balance hero card | Available now (`RM950.00`), `Pending` pill (`RM2,000.00`), `[Scan]` & `[Manual]` | Tap `How it adds up` to open a breakdown sheet. Negative funds show `RM50.00 short`. |
| **Spending donut chart** *(new in v3)* | SVG ring (max 5 categories + `Other`, `2 px` white slice gap), hollow centre (`RM350.00` / `Spent`), interactive category chips below | Tap, hover or `Tab` to a slice/chip to preview that category in the centre (`Food · RM200.00 · 57%`). Press `Enter` or tap chip link to open filtered Expenses. Shows neutral ring at `RM0.00`. |
| **Category icon badge** *(new in v3)* | `36 × 36 px` rounded square in category tint + `20 px` outline SVG icon | Reused across donut chips, expense rows and budget cards for instant scanning. |
| **Snap-scroll pill strip** *(new in v3)* | Horizontal row of week pills (`W1`–`W14`) or category filter chips | Uses CSS `scroll-snap-type: x proximity` and preserves `scrollLeft` across filter taps (never resetting to `0` / `All weeks`). Aligns instantly on mount, glides locally via `strip.scrollTo` on selection, keeps header/strips stationary during in-place Expenses filtering, and produces zero page overflow on `360 px`. |
| Expense row | Category icon badge, merchant name, `28 Oct · Receipt`, right-aligned RM amount | Tap or `Enter` to open detail & receipt preview. Restore filter and scroll position on return. |
| Money field | Label, `RM` prefix, decimal input and short error slot | Request decimal keyboard. Preserve input after any rejected save. |
| Receipt viewer | Original / Enhanced toggle, page switcher, zoom controls | Sticky left pane on desktop; slide-up bottom sheet on mobile (`View original`). Preserves edits, zoom and page. |
| Review warning | Field name, plain message (`Photo looks blurry`) and fix link | Jump straight to the affected field. Never show raw blur floats or OCR engine names. |
| Duplicate prompt | Side-by-side / stacked purchase cards highlighting differences | Default action opens existing record. `Save as separate` opens only with distinct time/reference + reason. |
| Funding row | Source badge, amount, expected/received date and `Mark received` | Opens bottom sheet supporting full or partial payment with live remainder preview. |
| Category limit card | Category icon badge, spent vs limit bar, remaining/over text | Mirrors donut data as readable bars and text. Includes zero-spend categories. |
| **Slide-up bottom sheet** *(new in v3)* | Handle bar, title, concise body, primary/cancel buttons | Used for `+` Add menu, `How it adds up`, `Mark received`, mobile `View original` and close-term confirm. Restores focus on dismiss. |

Use short, specific action labels: **Save**, **Scan receipt**, **Mark received**, **Close term**. Keep server errors visible until fixed.
