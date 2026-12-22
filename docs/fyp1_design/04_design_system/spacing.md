# Responsive layout and scroll feel

Design for a `360 dp` phone first. Verify at `320`, `390`, `430`, `600`, `840` and `1280 dp`. Let available width decide when columns fit, with zero accidental horizontal overflow.

## Spacing scale

| Space | Purpose |
| --- | --- |
| 4 dp | Field label to hint |
| 8 dp | Icon to label, paired pills |
| 12 dp | Between related controls and list rows |
| 16 dp | Narrow page margin and card padding |
| 20 dp | Between bento cards |
| 24 dp | Between sections or two-pane columns |
| 32 dp | Expanded tablet page margin |

Target **`48 × 48 dp`** Material 3 touch targets (`44 dp` compact minimum). Wrap screens in `SafeArea` and `Scaffold(resizeToAvoidBottomInset: true)` so content stays clear of notches, gesture bars, and the soft keyboard.

## App-shell viewport and native scroll feel (v5 Flutter)

- **Phone (`< 600 dp`):** Use `Scaffold` + `SafeArea` with one dedicated `CustomScrollView` / `ListView` using platform scroll physics (`BouncingScrollPhysics` / Android `ClampingScrollPhysics`) and `EdgeInsets` bottom clearance for the `NavigationBar`.
- **Sticky translucent header:** Use `SliverAppBar(pinned: true)` (light frosted surface) so focused inputs remain clear of top chrome and soft keyboards.
- **Persistent horizontal pill strips:** Replace cramped 14-column charts and wide tables on narrow phones with horizontal `ListView` rows of `ChoiceChip`s holding a persistent `ScrollController` (zero scrollbar clutter, smooth momentum swipe, preserving offset across taps).

## Three adaptive layout tiers

| Tier | Width | Layout |
| --- | --- | --- |
| Phone portrait | `320–599 dp` | Single-column card stack, pinned top bar, bottom `NavigationBar` (4 destinations + central `+` button), `showModalBottomSheet` sheets and `View original` modal sheet. |
| Foldable / split window | `600–839 dp` | Two-column bento dashboard (`Balance` card beside `Spending donut` card), responsive 2-column category grid, expandable receipt preview above the active form. |
| Expanded tablet | `>= 840 dp` | Persistent `NavigationRail` (`80–248 dp`), centred content cap (`1180 dp`), bento dashboard (`Balance` + `Donut` above `Recent`), 14-week chart above category limit grid, two-pane receipt review (`Original` beside editable form). |

When `200%` text zoom compresses two columns below readable width, collapse gracefully back to one column.
