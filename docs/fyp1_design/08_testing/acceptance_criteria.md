# FYP1 acceptance checklist

These are proposed release checks. Tick a box only when an integrated run supplies evidence. Historical scanner tests cover individual components.

- [ ] **R1 · Offline capture** — JPG, PNG and PDF produce editable drafts. Bad files have a recovery path. Record the CPU, offline conditions and time to review. F1–F4, F18.
- [ ] **R2 · Review** — Corrected values persist, unconfirmed drafts leave totals untouched and manual entry works without an attachment. F4, F5, F14, F17, F20–F21.
- [ ] **R3 · Duplicate prevention** — Reuploads, altered copies and retries produce one debit per purchase. Distinct purchases have a review path. F6–F9, F22.
- [ ] **R4 · Aid** — Pending money is excluded from available funds. A partial or repeated payment updates the outstanding amount exactly once. F10–F12.
- [ ] **R5 · Semester** — Week boundaries, category totals, overspending and rollover reconcile to the ledger. F13–F16, F19.
- [ ] **Holiday and editing rules** — Verify a break purchase, changes of date, category and amount, conflict handling and a reviewed repeat. F19–F22.
- [ ] **Responsive Flask demonstration** — Complete all five features in the local browser, including narrow-screen review, file upload and manual recovery. Verify the `100dvh` app shell, horizontal snap-scrolling week/category pills with zero overflow at `360 px`, and `prefers-reduced-motion` support. Record browser size, laptop configuration and offline results. F24.
- [ ] **Consumer clarity and visual dashboard (v3)** — Confirm zero CLI commands, library names, hash/revision IDs, raw blur floats or developer banners appear in student views. Verify the Home Spending Donut reconciles to confirmed category totals, updates its centre KPI on tap and keyboard focus (`Tab`/`Enter`), and renders a neutral ring at `RM0.00`.
- [ ] **Scanner ML evaluation and promotion gate (v4)** — Before replacing the default RapidOCR parser (`M0`) with a fine-tuned model (`M1`/`M2`), publish `evaluation.json` and redacted `EVALUATION.md` covering `hf_test (n=97)` and `campus_ood (n=19)` with Precision, Recall, F1, Macro/Micro-F1, Exact-Match Accuracy, ANLS/CER, ECE, offline CPU latency (`p50 ≤ 5.0 s`), and peak RSS (`≤ 1,024 MB`). Confirm every scan still routes through human Review. See [evaluation protocol](../07_ai_pipeline/evaluation_metrics.md) and [fine-tuning plan](../07_ai_pipeline/vlm_finetuning_plan.md).
- [ ] **Usability** — Complete every main task at narrow and wide widths. Test keyboard navigation, zoom, warning text and form recovery.
- [ ] **Recovery** — Verify rollback, restart and restore including the receipt originals. F17 and failure cases.
- [ ] **Report evidence** — Capture the dashboard, scan and review, funding and budget views using fictional data. Document the tested build and known limitations.

For FYP1, run F1–F22 and F24. F23 is reserved for the final standalone Flutter build.

For each [case](test_cases.md), record build, date, platform, input, expected result, actual result, pass or fail and evidence link. Mark unexecuted cases as pending.
