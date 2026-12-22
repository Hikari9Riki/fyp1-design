# Colour roles

Use these semantic tokens inside Flutter Material 3 `ColorScheme` and a custom `ThemeExtension` across the standalone FYP1/FYP2 mobile app. Every text pair keeps a minimum contrast target of 4.5 to 1. Preserve meaning when adding future themes.

## Core semantic roles

| Role | Foreground | Background | Example |
| --- | --- | --- | --- |
| Body text | #172B38 | #FFFFFF | Available funds and merchant names |
| Supporting text | #485E6B | #F5F8FA | Dates and short category hints |
| Primary action | #FFFFFF | #006858 | Save expense |
| Focus outline | #1554B0 | #FFFFFF | Keyboard focus around a control |
| Received | #155B43 | #E5F6ED | Checkmark and “Received” |
| Pending or review | #774900 | #FFF2CF | Clock and “Pending” or field warning |
| Error or over plan | #9C2832 | #FDEBED | Overage badge and shortfall text |

## Category donut and icon-badge palette

Use distinct, colourblind-aware hues for the Spending Donut Chart (maximum **5 categories + Other**) and pair each hue with a tinted `36 × 36 px` icon badge so adjacent slices and list rows never rely on colour alone. Separate adjacent donut slices with a `2 px` `#FFFFFF` stroke.

| Category | Chart / icon stroke | Badge tint | Icon cue |
| --- | --- | --- | --- |
| Food | #006858 | #E5F6ED | Utensils |
| Transport | #1D5FBF | #EAF1FC | Bus |
| Academic | #6B3FA0 | #F2ECFA | Book |
| Mobile & Data | #0E7490 | #E6F6F9 | Phone / signal |
| Personal | #B45309 | #FEF3C7 | Shopping bag |
| Other (grouped 6th+) | #526675 | #EDF1F4 | Grid / tag |
| Empty track (`RM0.00` spent) | #CBD7DE | #E3ECF0 | Neutral ring |

## Surfaces and elevation

| Token | Value | Use |
| --- | --- | --- |
| Page surface | #F5F8FA | App background beneath cards |
| Card surface | #FFFFFF | Panels, donut card, bottom sheets |
| Card shadow | `0 2px 8px rgba(23, 43, 56, 0.05)` | Subtle lift replacing heavy outlines |
| Sticky bar | `rgba(255, 255, 255, 0.88)` + `blur(12px)` | Mobile top bar while scrolling |
| Divider | #DCE5EB | Thin row separators |

Display planned amounts as an outlined bar and actuals as a solid bar with RM values. Add a text label for overages. Keep a white gap around the focus outline on filled buttons.
