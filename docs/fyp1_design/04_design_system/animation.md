# Motion and feedback

Motion clarifies where content came from and confirms user actions instantly without delaying fast entry. Animate only GPU-composited properties (`transform`, `opacity`, and SVG `stroke-dashoffset`).

## Easing and duration tokens (Material Design 3)

| Token | Value | Use |
| --- | --- | --- |
| `--ease-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Active tabs, hover states, donut slice highlight |
| `--ease-enter` | `cubic-bezier(0.05, 0.7, 0.1, 1)` | Bottom sheets, drawers and entering cards |
| `--ease-exit` | `cubic-bezier(0.3, 0, 0.8, 0.15)` | Dismissing sheets and closing dialogs |

## Interaction choreography

| Event | Default behaviour | Reduced motion |
| --- | --- | --- |
| Initial Spending Donut draw | Sweep SVG arcs cleanly via `stroke-dashoffset` over `420 ms` (`--ease-enter`) | Render final arcs immediately |
| Tap, hover or focus a donut slice / chip | Pop active arc outward `4 px` and cross-fade centre label over `140 ms` | Update centre label immediately |
| Progress bars on Budget | Fill width smoothly over `320 ms` (`--ease-standard`) | Render final width immediately |
| Tap primary button or card | Tactile press feedback `scale(0.98)` over `90 ms` | Subtle border/background shift only |
| Open bottom sheet (`+`, `Original`, `Mark received`) | Fade backdrop `160 ms` and slide sheet up `260 ms` (`--ease-enter`), moving focus inside | Open immediately with same focus handling |
| Close bottom sheet | Slide down `180 ms` (`--ease-exit`) and restore focus to trigger | Close immediately with same focus handling |
| Select week or category pill | Update active state, filtered total, URL (`history.pushState`) and rows in place — zero full-page reload and zero replay of entrance animations on headers or pill strips. Keep the strip's current `scrollLeft` and glide locally via `strip.scrollTo` (never jump back to `All weeks`); align instantly on initial mount. Cross-fade only `.expenses-list-body` over `150 ms` (`--ease-standard`) | Replace rows and align strip immediately without sliding |
| Scan a receipt | Subtle skeleton shimmer with honest stage chip (`Checking file` → `Reading receipt` → `Ready`) | Keep stage label and static indicator |
| Save an expense or payment | Announce confirmation toast (`RM28.50 saved`) and refresh totals once confirmed | Same toast and instant update |

Always respect `@media (prefers-reduced-motion: reduce)`. Keep monetary balances steady during pending requests. Avoid invented progress percentages, bouncing icons and rolling balance counters.
