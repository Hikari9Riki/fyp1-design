# Reusable interface components

Use the same names and states in wireframes, Flutter widgets and tests. Keep one primary action per task. Use `12 dp` radius for controls, `16 dp` for cards, `20 dp` top corners for `showModalBottomSheet` sheets, a soft surface shadow and a single locally bundled outline icon set.

| Component | Required content | Interaction and edge cases |
| --- | --- | --- |
| Semester pill | Short term name + current week (`Week 4`) | Tap to switch terms or open Setup. Closed terms display a `Closed` badge. |
| Balance hero card | Available now (`RM950.00`), `Pending` pill (`RM2,000.00`), `[Scan]` & `[Manual]` | Tap `How it adds up` to open a breakdown sheet. Negative funds show `RM50.00 short`. |
| **Spending donut chart** *(v3 → Flutter `CustomPainter`)* | `CustomPainter` ring (max 5 categories + `Other`, `2 dp` white slice gap), hollow centre (`RM350.00` / `Spent`), interactive category chips below | Tap or focus a slice/chip to pop outward `4 dp` and preview that category in the centre (`Food · RM200.00 · 57%`). Activate to open filtered Expenses. Shows neutral ring at `RM0.00`. |
| **Category icon badge** *(v3 → Flutter widget)* | `36 × 36 dp` rounded square in category tint + `20 dp` outline icon | Reused across donut chips, expense rows and budget cards for instant scanning. |
| **Persistent pill strip** *(v4.1 → Flutter `ListView`)* | Horizontal `ListView` of week `ChoiceChip`s (`W1`–`W14`) or category filter chips | Holds a persistent `ScrollController` across filter taps (never resetting offset to `0.0` / `All weeks`). Aligns via `jumpTo` on initial mount, glides locally via `animateTo` on selection, keeps header/strips mounted during in-place Expenses filtering, and produces zero overflow at `360 dp`. |
| Expense row | Category icon badge, merchant name, `28 Oct · Receipt`, right-aligned RM amount | Tap to open detail & receipt preview. Restore filter and scroll position on return. |
| Money field | Label, `RM` prefix, decimal `TextFormField` and short error slot | Request decimal numeric keyboard (`TextInputType.numberWithOptions(decimal: true)`). Preserve input after any rejected save. |
| Receipt viewer | Original / Enhanced toggle, page switcher, `InteractiveViewer` pinch-zoom | Persistent left pane on expanded tablets (`>= 840 dp`); `showModalBottomSheet` on phones (`View original`). Preserves edits, zoom and page. |
| Review warning | Field name, plain message (`Photo looks blurry`) and fix link | Jump straight to the affected field. Never show raw blur floats or OCR engine names. |
| Duplicate prompt | Side-by-side / stacked purchase cards highlighting differences | Default action opens existing record. `Save as separate` opens only with distinct time/reference + reason. |
| Funding row | Source badge, amount, expected/received date and `Mark received` | Opens bottom sheet supporting full or partial payment with live remainder preview. |
| Category limit card | Category icon badge, spent vs limit bar, remaining/over text | Mirrors donut data as readable bars and text. Includes zero-spend categories. |
| **Modal bottom sheet** *(v3 → `showModalBottomSheet`)* | Drag handle, title, concise body, primary/cancel buttons | Used for `+` Add menu, `How it adds up`, `Mark received`, mobile `View original` and close-term confirm. Restores focus on dismiss. |

Use short, specific action labels: **Save**, **Scan receipt**, **Mark received**, **Close term**. Keep validation errors visible until fixed.
