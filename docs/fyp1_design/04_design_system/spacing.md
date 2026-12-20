# Responsive layout and scroll feel

Design for a `360 px` phone first. Verify at `320`, `390`, `430`, `768`, `1280` and `1440 px`. Let available space decide when columns fit, with zero accidental horizontal page overflow.

## Spacing scale

| Space | Purpose |
| --- | --- |
| 4 px | Field label to hint |
| 8 px | Icon to label, paired pills |
| 12 px | Between related controls and list rows |
| 16 px | Narrow page margin and card padding |
| 20 px | Between bento cards |
| 24 px | Between sections or desktop columns |
| 32 px | Wide desktop page margin |

Use at least `44 × 44 px` for touch targets. Reserve bottom padding for the navigation bar plus `env(safe-area-inset-bottom, 0px)`.

## App-shell viewport and native scroll feel (v3)

- **Phone (`320–480 px`):** Use a `100dvh` app shell with locked outer body and one dedicated scroll container (`overflow-y: auto`, `overscroll-behavior-y: contain`, `-webkit-overflow-scrolling: touch`) so mobile browser URL bars never jump mid-scroll and overlays never chain scroll to the background page.
- **Sticky translucent header:** Frosted top bar (`backdrop-filter: blur(12px)`) with `scroll-padding-top: 68px` and `scroll-padding-bottom: 92px` so focused inputs stay clear of chrome and keyboards.
- **Snap-scroll strips:** Replace cramped 14-column charts and wide tables on narrow widths with horizontal pill carousels using `scroll-snap-type: x proximity` and `scroll-snap-align: center` (hidden scrollbars, momentum swipe).

## Three adaptive layout tiers

| Tier | Width | Layout |
| --- | --- | --- |
| Phone | `320–480 px` | Single-column card stack, frosted top bar, bottom 5-item nav with central `+` button, bottom-sheet modals and mobile `View original` sheet. |
| Tablet / split window | `481–899 px` | Two-column bento dashboard (`Balance` card beside `Spending donut` card), responsive 2-column category grid, expandable receipt preview. |
| Desktop | `900–1440 px` | Persistent left navigation rail (`248 px`), content cap `1180 px`, bento dashboard (`Balance` + `Donut` above `Recent`), 14-week chart above category limit grid, sticky two-pane receipt review (`Original` beside editable form). |

When `200%` text zoom compresses two columns below readable width, collapse gracefully back to one column.
