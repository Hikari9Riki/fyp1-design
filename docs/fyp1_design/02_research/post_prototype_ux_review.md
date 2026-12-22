# Post-prototype visual and interaction review

**Historical v3 UX review (21 December 2026) · Evidence from testing the early v2 web build, carried into v5 standalone Flutter mobile**

Testing the early v2 web prototype showed that all five financial flows operate correctly, yet the interface read like an engineering harness rather than a student budgeting app. This historical note records the six usability issues observed, ties each fix to UX and platform guidance, and translates the concrete copy, chart, scroll and motion rules directly into our v5 standalone Flutter mobile design.

[Observed issues](#six-issues-observed-in-the-v2-build) · [Copy rewrites](#developer-to-student-microcopy) · [Visual chart rule](#why-a-spending-donut-belongs-on-home) · [Scroll and motion](#responsive-app-shell-scroll-and-motion) · [Checks](#formative-evaluation-checks)

## Six issues observed in the v2 build

| Issue | What appeared in v2 | Evidence and design principle | v3 design decision |
| --- | --- | --- | --- |
| Developer mental-model leakage | Commands (`python app.py`), library names (`OpenCV`, `PyMuPDF`, `RapidOCR`), internal counters (`Revision 1`, `Sharpness: 84.2`) and deployment banners appeared inside student screens. | Jakob Nielsen's 2nd heuristic — [Match between system and the real world](https://www.nngroup.com/articles/match-system-real-world/) and [user mental models](https://www.nngroup.com/articles/mental-models/). Users think in receipts, money and weeks, not pipelines or revisions. | Remove every CLI command, package name, hash/revision label, float sharpness score and mode banner from student views. Keep developer instructions strictly in `README.md`. |
| High word density | Paragraph-length subtitles beneath headings, repeated disclaimers ("Pending aid is kept separate...") and verbose rows slowed phone scanning between classes. | [Progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/) keeps primary screens scannable and reveals explanations only on demand (for example, inside a **How it adds up** bottom sheet). | Cap titles at 1–3 words, drop explanatory subtitles under headings, cap buttons at 1–3 words and badges at 1–2 words. |
| No visual spending proportion on Home | Text totals and one horizontal bar hid how `RM350.00` split across categories (`RM200` Food, `RM60` Academic, `RM50` Transport, `RM40` Mobile). | Skau and Kosara's arc-length perception study ([EuroVis 2016](https://kosara.net/papers/2016/Skau-EuroVis-2016.pdf)) and consumer finance patterns in MAE, Spendee and Revolut. | Add a **Spending donut chart** on Home (max 5 slices + *Other*, `RM350.00` / `Spent` in the hollow centre, interactive category chips below). Keep progress bars for spent vs category limit. |
| Text-only rows and categories | Lists rendered plain strings without visual anchors, making Food, Transport and Academic rows hard to distinguish at a glance. | Pre-attentive recognition via consistent colour + outline-icon badges reduces reading effort on small screens. | Pair every category chip, expense row and budget card with a `36 × 36 px` tinted category icon badge and a compact 2-part meta line (`28 Oct · Receipt`). |
| Website-like responsiveness and scroll friction | Outer document scrolling with `100vh` caused mobile URL-bar jumps, 14-column mini-bars cramped `360 px` screens, and modal overlays allowed background scroll chaining. | Dynamic viewport sizing ([`100dvh`](https://web.dev/blog/viewport-units)), [`overscroll-behavior-y: contain`](https://developer.mozilla.org/en-US/docs/Web/CSS/overscroll-behavior) and CSS [`scroll-snap-type`](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-type). | Use a `100dvh` app shell with contained scroll area, sticky frosted header, bottom safe-area inset and horizontal snap-scrolling pill strips for weeks and categories. |
| Abrupt, static transitions | Tabs, sheets, charts and forms swapped instantaneously without spatial feedback or tactile press states. | [Material Design 3 motion tokens](https://m3.material.io/styles/motion/easing-and-duration/tokens-specs) provide GPU-composited (`transform`, `opacity`) easing curves that feel responsive without delaying tasks. | Use M3 emphasized easing curves for sheet slides (`260 ms`), donut sweep (`420 ms`), progress fill (`320 ms`) and press scale (`0.98`, `90 ms`), respecting `prefers-reduced-motion`. |

## Developer-to-student microcopy

Every string shown to a student should pass one test: *"Would a first-year student say this to a friend?"*

| v2 developer-centric wording | v3 student wording | Why |
| --- | --- | --- |
| `Processes locally with OpenCV, PyMuPDF, and RapidOCR — no internet needed.` | *(Remove subtitle)* — Title: `Scan receipt` | Students do not need stack names to upload a receipt. |
| `Run python app.py or open in GitHub Codespaces for RapidOCR.` | *(Removed from UI; lives only in `README.md`)* | CLI commands never belong in a consumer screen. |
| `GitHub Pages Interactive Edition (browser storage) · Full Python/RapidOCR server available in repository` | *(Removed from main views; optional subtle About link)* | Eliminates prototype/engineering noise above the fold. |
| `Revision 2 · Budget week 4 of 14` | `28 Oct · Week 4` | Database revision counters belong in internal logs, not headers. |
| `Drafts contribute RM0.00 to spending until confirmed.` | `Draft` *(badge)* · `Save to count` *(hint in review only)* | Removes repetitive disclaimer paragraphs. |
| `Sharpness: 42.1` | `Photo looks blurry` | Replaces raw Laplacian variance float with actionable human wording. |
| `Pending aid (excluded from available funds until received)` | `Pending` · `RM2,000.00` *(tap to view note)* | Short status label plus on-demand explanation. |
| `Record payment (full or partial)` | `Mark received` | Action-first button; partial amount sits cleanly inside the sheet. |
| `Select a budget category that belongs to this semester.` | `Pick a category` | Direct error next to the field. |
| `14 continuous weeks including holidays (5 Oct 2026 – 10 Jan 2027)` | `14 weeks · 5 Oct – 10 Jan` *(chip in setup: `Includes breaks`)* | Communicates the holiday rule in two words instead of a sentence. |

## Why a spending donut belongs on Home

A **donut chart** answers *"Where did my money go?"* in under two seconds while the hollow centre holds the single primary KPI (**`RM350.00` / `Spent`**). To stay accurate and accessible:

- Cap visible slices at **5 categories + `Other`** (grouping 6th+ smallest categories so arcs remain legible).
- Separate adjacent slices with a `2 px` `#FFFFFF` gap so colour is never the sole boundary cue.
- Update the hollow centre dynamically on tap, hover or keyboard focus (`Food` / `RM200.00` / `57%`).
- Pair the ring with interactive **category icon chips** displaying exact RM and `%` values as text, so colourblind and screen-reader users get identical precision.
- Never use a donut for *spent vs budget limit* (a budget can exceed 100%); keep horizontal progress bars for category limits and remaining plan.

## Responsive app-shell scroll and motion

- Lock outer viewport height to `100dvh` on phones (`320–480 px`) and scroll only the inner content area with `overscroll-behavior-y: contain` and `-webkit-overflow-scrolling: touch` so mobile browser chrome never jumps or triggers accidental pull-to-refresh.
- Replace wide horizontal HTML tables on narrow screens with card rows and horizontal snap-scroll strips (`scroll-snap-type: x proximity`) for the 14 budget weeks and category filters.
- Put secondary workflows (`+` Add options, `How it adds up`, `Mark received`, mobile `View original`) into spring-eased bottom sheets rather than inline page expansion.
- Animate only GPU-friendly properties (`transform`, `opacity`, SVG `stroke-dashoffset`), keep financial balances stable while saving (no rolling number tickers), and disable decorative movement under `prefers-reduced-motion: reduce`.

## v5 Flutter mobile translation

Because v5 delivers FYP1 directly as a standalone offline Flutter mobile application, each v3 web UX fix maps to a native Flutter Material 3 counterpart:

| v3 web prototype fix | v5 native Flutter counterpart |
| --- | --- |
| `100dvh` app shell + `overscroll-behavior-y: contain` | `Scaffold` + `SafeArea` + single `CustomScrollView` / `ListView` with platform scroll physics |
| CSS `scroll-snap-type` pill strips preserving `scrollLeft` | Horizontal `ListView` of `ChoiceChip`s holding a persistent `ScrollController` (gliding locally via `animateTo`, never resetting to `0.0` / `All weeks`) |
| Animated list cross-fade without page reload | `AnimatedSwitcher` (`150 ms`) wrapping only the expense rows container inside a stationary header and filter strips |
| SVG spending donut | `CustomPainter` Spending Donut (`420 ms` sweep, `4 dp` active pop, neutral ring at `RM0.00`) |
| Slide-up HTML bottom sheets | `showModalBottomSheet` with drag handle, focus trap and focus return |
| `@media (prefers-reduced-motion: reduce)` | `MediaQuery.disableAnimationsOf(context)` |

## Formative evaluation checks

Run these quick checks alongside the [student usability session](user_research.md) on a physical Android phone (`360–430 dp`) and split-screen / tablet width (`>= 600 dp`):

1. **5-second glance test:** Without reading paragraphs, can a student name their available balance, pending aid and top spending category from the Home donut?
2. **Zero-jargon sweep:** Confirm zero CLI commands, package names, revision IDs, hash strings or raw float scores appear anywhere on student screens.
3. **One-thumb navigation and scroll:** Swipe through budget week pills, open and dismiss the `+` bottom sheet and receipt viewer drawer, and confirm zero horizontal overflow and smooth momentum scrolling.
