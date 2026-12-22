# Navigation and content

Use four destinations and a central **Add** action. The action opens a choice of scan, upload or manual entry. Dismissing the choice returns to the current destination.

| Compact navigation | Wide navigation | Contents |
| --- | --- | --- |
| Home | Dashboard | Balance hero card, Spending Donut + category icon chips, plan bar and compact recent list |
| Expenses | Expenses | Snap-scroll week/category pills, icon-badged history, drafts and detail view |
| Add | Add expense | Bottom sheet choosing Scan/Upload or Manual entry |
| Budget | Semester budget | Persistent week pill strip (full 14-week chart on tablets `>= 840 dp`), category limit bars and term close sheet |
| Funding | Funding | Pending vs Received cards with `Mark received` bottom sheet |

- Place the four destinations (`Home`, `Expenses`, `Budget`, `Funding`) plus central `+` action along the bottom Material 3 `NavigationBar` on phones (`< 840 dp`). Switch to a persistent `NavigationRail` with a prominent Add expense button on expanded tablets (`>= 840 dp`). Show the current destination in words and with a selection indicator.

## Entry and return paths

- First launch opens Home with **Set up semester**. A saved term opens on the current week. Before the start date, show the start date. After the end date, show the term summary.
- Opening Food from Budget navigates to `/expenses` with typed `ExpensesFilterState` (`semesterId`, `categoryId`, `weekNumber`). Back restores the Budget scroll position.
- A saved expense opens in detail view. Edit is available within an open term. Return to the same filtered list after saving.
- A saved draft opens in Review. Closing Review preserves it for later. Discard asks for confirmation.
- After a successful save, offer **View expense** and refresh the originating view. Keep the current semester in the page heading throughout.
