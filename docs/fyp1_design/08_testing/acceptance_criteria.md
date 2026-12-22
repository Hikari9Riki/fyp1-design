# FYP1 acceptance checklist

These are proposed release checks. Tick a box only when an integrated run supplies evidence. Historical scanner tests cover individual components.

- [ ] **R1 · Offline capture** — JPG, PNG and PDF produce editable drafts on-device in airplane mode. Bad files and camera permission denial have a recovery path. Record the phone model, OS, and warm scan time. F1–F4, F18, F23.
- [ ] **R2 · Review** — Corrected values persist, unconfirmed drafts leave totals untouched and manual entry works without an attachment. F4, F5, F14, F17, F20–F21.
- [ ] **R3 · Duplicate prevention** — Reuploads, altered copies and retries produce one debit per purchase. Distinct purchases have a review path. F6–F9, F22.
- [ ] **R4 · Aid** — Pending money is excluded from available funds. A partial or repeated payment updates the outstanding amount exactly once. F10–F12.
- [ ] **R5 · Semester** — Week boundaries, category totals, overspending and rollover reconcile to the ledger. F13–F16, F19.
- [ ] **Holiday and editing rules** — Verify a break purchase, changes of date, category and amount, conflict handling and a reviewed repeat. F19–F22.
- [ ] **Standalone Flutter mobile demonstration** — Complete all five features directly on a physical Android smartphone in airplane mode with the laptop off (`F18`, `F23`). Verify Flutter `SafeArea` + `Scaffold` single-scroll viewport, persistent `ScrollController` horizontal week/category pill strips with zero overflow at `360 dp` and zero reset to `All weeks`, `150 ms` `AnimatedSwitcher` list cross-fade, adaptive split-screen/tablet layout (`>= 600 dp`), `200%` text scaling, background/resume draft preservation, and `MediaQuery.disableAnimationsOf(context)`. F23–F24.
- [ ] **Consumer clarity and visual dashboard (v3)** — Confirm zero CLI commands, library/framework names (`Flutter`, `Dart`, `ONNX`, `ML Kit`, `SQLite`), hash/revision IDs, raw blur floats or developer banners appear in student views. Verify the Home `CustomPainter` Spending Donut reconciles to confirmed category totals, updates its centre KPI on tap and focus, and renders a neutral ring at `RM0.00`.
- [ ] **Scanner ML evaluation and promotion gate (v4 → v5 mobile)** — Before replacing `M0` with a fine-tuned model (`M1`/`M2`), publish `evaluation.json` and redacted `EVALUATION.md` covering `hf_test (n=97)` and `campus_ood (n=19)` with Precision, Recall, F1, Macro/Micro-F1, Exact-Match Accuracy, ANLS/CER, ECE, offline desktop batch CPU latency (`p50 ≤ 5.0 s`, peak RSS `≤ 1,024 MB`), **and** on-device Android gates (warm scan `p50 ≤ 3.5 s`, `p95 ≤ 6.0 s`, memory delta `≤ 350 MB`, `M2` head `< 50 MB`, Python-to-Dart ONNX parity). Confirm every scan still routes through human Review. See [evaluation protocol](../07_ai_pipeline/evaluation_metrics.md) and [fine-tuning plan](../07_ai_pipeline/vlm_finetuning_plan.md).
- [ ] **Usability** — Complete every main task on phone portrait (`360 dp`) and split-screen/tablet width (`>= 600 dp`). Test touch targets (`48 dp`), `200%` text scaling, screen-reader labels, warning text and form recovery.
- [ ] **Recovery** — Verify rollback, force-close restart, app background/resume mid-review, and `.zip` backup/restore including receipt originals. F17, F24 and failure cases.
- [ ] **Report evidence** — Capture mobile screenshots of Home, Scan & Review, Expenses, Funding and Budget using fictional data. Document the tested APK build, device specs, and known limitations.

**For FYP1, all 24 cases (`F1–F24`) are required** on the standalone offline Flutter mobile application.

For each [case](test_cases.md), record build, date, platform, input, expected result, actual result, pass or fail and evidence link. Mark unexecuted cases as pending.
