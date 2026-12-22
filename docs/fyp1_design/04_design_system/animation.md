# Motion and feedback

Motion clarifies where content came from and confirms user actions instantly without delaying fast entry. Animate lightweight composited layers in Flutter (`Transform`, `Opacity`, and `CustomPainter` arc sweeps) on a 60 fps UI thread.

## Easing and duration tokens (Material Design 3 / Flutter `Curves`)

| Token | Flutter `Curve` | Use |
| --- | --- | --- |
| `easeStandard` | `Cubic(0.2, 0.0, 0.0, 1.0)` | Active chips, donut slice highlight, list cross-fade |
| `easeEnter` | `Cubic(0.05, 0.7, 0.1, 1.0)` | Bottom sheets, entering cards, donut sweep |
| `easeExit` | `Cubic(0.3, 0.0, 0.8, 0.15)` | Dismissing sheets and closing dialogs |

## Interaction choreography

| Event | Default behaviour | Reduced motion |
| --- | --- | --- |
| Initial Spending Donut draw | Sweep `CustomPainter` arcs via `AnimationController` over `420 ms` (`easeEnter`) | Render final arcs immediately |
| Tap or focus a donut slice / chip | Pop active arc outward `4 dp` and cross-fade centre label over `140 ms` | Update centre label immediately |
| Progress bars on Budget | Animate `FractionallySizedBox` width over `320 ms` (`easeStandard`) | Render final width immediately |
| Tap primary button or card | Tactile `AnimatedScale(0.98)` over `90 ms` | Subtle tint shift only |
| Open bottom sheet (`+`, `Original`, `Mark received`) | `showModalBottomSheet` backdrop fade `160 ms` + slide up `260 ms` (`easeEnter`), moving focus inside | Open immediately with same focus handling |
| Close bottom sheet | Slide down `180 ms` (`easeExit`) and restore focus to trigger | Close immediately with same focus handling |
| Select week or category pill | Update `ExpensesFilterState`, filtered total and rows **in place** — zero route recreation and zero replay of entrance animations on headers or pill strips. Preserve the horizontal `ListView`'s `ScrollController` offset and glide locally via `animateTo` (never jump back to `0.0` / `All weeks`); align with `jumpTo` on initial mount. Wrap only the expense rows container in `AnimatedSwitcher` (`150 ms`, `easeStandard`) | Replace rows and align strip immediately without sliding |
| Scan a receipt | Subtle skeleton shimmer with honest stage chip (`Checking file` → `Reading receipt` → `Ready`) | Keep stage label and static indicator |
| Save an expense or payment | Show `SnackBar` confirmation (`RM28.50 saved`) and refresh totals once committed | Same `SnackBar` and instant update |

Always check `MediaQuery.disableAnimationsOf(context)` and disable decorative movement when reduced motion is enabled. Keep monetary balances steady during pending operations. Avoid invented progress percentages, bouncing icons and rolling balance counters.
