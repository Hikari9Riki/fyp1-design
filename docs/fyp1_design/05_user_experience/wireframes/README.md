# Wireframes (v5 Flutter mobile) · Week 4

Low-word-count, consumer-first sketches for the standalone offline FYP1/FYP2 Flutter mobile app. Zero developer commands, framework/engine names or revision IDs appear in student screens. Follow the [Week 4 example data](../../DESIGN_REQUIREMENTS.md) and [v3 visual review](../../02_research/post_prototype_ux_review.md).

## Home · Balance hero + Spending Donut

On phones (`< 600 dp`), Home stacks **Balance → Spending Donut → Recent** inside a Flutter `SafeArea` + `Scaffold` single-scroll viewport. On foldables and expanded tablets (`>= 600 dp`), **Balance** and **Spending Donut** sit side by side in a bento row.

```text
┌────────────────────────────────┐    ┌────────────────────────────────┐
│ Semester 1 · Wk 4       [Hide] │    │ Add expense              Close │
│ 26 Oct – 1 Nov                 │    │ ────────────────────────────── │
│ ┌────────────────────────────┐ │    │ [ Camera / Scan receipt      ] │
│ │ Available now     ⓘ        │ │    │ [ Upload JPG, PNG or PDF     ] │
│ │ RM950.00                   │ │    │                                │
│ │ [ Pending  RM2,000.00 ]    │ │    │ [ Enter manually             ] │
│ │ [ Scan ]      [ Manual ]   │ │    └────────────────────────────────┘
│ └────────────────────────────┘ │      Slide-up bottom sheet on "+"
│ ┌────────────────────────────┐ │
│ │ Spending       RM1,050 left│ │
│ │      ╭──────────╮          │ │
│ │    ╱   RM350.00   ╲        │ │
│ │   │     Spent      │       │ │
│ │    ╲              ╱        │ │
│ │      ╰──────────╯          │ │
│ │ [🍽 Food 57%] [📚 Books 17%]│ │
│ │ [🚌 Ride 14%] [📱 Data 11%] │ │
│ └────────────────────────────┘ │
│ Recent                 See all │
│ 🍽 Campus Bistro   -RM50.00    │
│    21 Oct · Manual             │
│ 📱 Data Plan       -RM40.00    │
│    22 Oct · Manual             │
│ Home Expenses  +  Budget Funds │
└────────────────────────────────┘
```

Tapping or focusing any donut slice or icon chip pops that arc outward `4 dp` and updates the centre label (e.g. `Food` / `RM200.00` / `57%`).

## Receipt review & duplicate sheet

```text
┌────────────────────────────────┐    ┌────────────────────────────────┐
│ Review                  [Draft]│    │ Already saved                  │
│ Merchant   [ Campus Café     ] │    │                                │
│ Date       [ 28 Oct 2026     ] │    │ 🍽 Campus Café                 │
│ Category   [ Food            ] │    │ 28 Oct · RM28.50               │
│ Total   RM [ 28.50 ] [Original]│    │                                │
│ ⚠ Photo looks blurry — check   │    │ [ Open saved expense         ] │
│ ▸ Items (2)                    │    │ [ Back to Home               ] │
│ [ Save ]      Finish later     │    └────────────────────────────────┘
└────────────────────────────────┘
```

On phones, **`[Original]`** opens a `showModalBottomSheet` containing an `InteractiveViewer` while preserving edits, page and zoom. On expanded tablets (`>= 840 dp`), the receipt sits in a persistent left pane beside the form. No float blur scores (`Sharpness: 42.1`) or library names appear.

## Funding sheet & swipeable 14-week budget

```text
┌────────────────────────────────┐    ┌────────────────────────────────┐
│ Funding                    [+] │    │ Budget           RM1,050 left  │
│ Available          RM1,421.50  │    │ ‹ [W2] [W3] [● W4 · Oct 26] ›  │
│                                │    │                                │
│ Pending            RM1,500.00  │    │ RM378.50 of RM1,400.00 plan    │
│ 🏦 PTPTN           RM1,500.00  │    │ ▓▓▓░░░░░░░░░░░░░               │
│    [ Mark received ]           │    │                                │
│                                │    │ 🍽 Food             RM471 left │
│ Received           RM1,700.00  │    │    ▓▓▓▓▓░░░░░░░ RM228 / RM700  │
│ 🎓 Scholarship     RM1,200.00  │    │ 🚌 Transport        RM150 left │
│ 🏦 PTPTN             RM500.00  │    │    ▓▓▓░░░░░░░░░ RM50 / RM200   │
└────────────────────────────────┘    └────────────────────────────────┘
```

Swipe the horizontal `ListView` week pill strip (persistent `ScrollController`, never resetting to `All weeks`) to inspect any of the 14 continuous weeks (including holiday week 7). On expanded tablets (`>= 840 dp`), show the full 14-week bar chart above the category limit grid.
