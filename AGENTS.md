# PocketLedger AI design versioning

These instructions apply to design work in `docs/fyp1_design/` for [Hikari9Riki/fyp1-design](https://github.com/Hikari9Riki/fyp1-design).

## Major revisions

Treat changes to feature scope, navigation, core user journeys, the visual system, architecture or financial rules as major revisions. A single file can contain a major change.

1. Read the current GitHub branch heads and identify the starting design commit. Preserve each stable design once under `archive/design-vN`. Reuse the existing snapshot when only minor wording or maintenance changes have followed it.
2. Create a fresh working branch from the intended starting commit, for example `design/v2-receipt-review`. Push the revision there. Keep related follow-up fixes on that branch.
3. Compare the changes with the starting version. Verify the remote commit and share the branch and comparison links. Keep major revisions separate from `main` until the user wants them merged.
4. When a revision becomes the next stable design, create the next unused archive branch at its exact commit. Preserve all earlier snapshots. Never force-push, move or delete an archive branch.

Small typo, link or formatting fixes can stay on the current working branch. Limit each push to the requested design files.

## Reuse an earlier design

[Phase 1 · archive/design-v1](https://github.com/Hikari9Riki/fyp1-design/tree/archive/design-v1) preserves [commit 764ed1c](https://github.com/Hikari9Riki/fyp1-design/commit/764ed1c7ba8381449f4a48f6bef400c2e43f0cc6). To reuse it, start a new working branch from that commit or copy selected files into the current working branch.
