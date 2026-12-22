# Implementation conventions (Flutter / Dart)

- Keep Flutter widgets focused on layout and interaction. Put financial rules, calendar math, and duplicate logic in pure Dart `domain/` and `application/` services reused by scan and manual entry.
- Name money fields with the suffix `_sen` as 64-bit Dart `int`. Parse decimal text via an exact fixed-point string parser at the boundary (never IEEE-754 `double` multiplication). Keep unknown OCR values distinct from zero (`null`).
- Use ISO dates (`YYYY-MM-DD`) and `DateTime.utc(y, m, d)` calendar differences for the 14-week term. Store audit timestamps in UTC and format locally for presentation.
- Use parameterized `sqflite` SQL, `PRAGMA foreign_keys = ON`, and explicit `db.transaction(...)` blocks for linked writes. Run image decoding, PDF rasterization, OCR, and ONNX inference inside a background Dart `Isolate` strictly outside SQLite write transactions.
- Use a stable `requestId` across retries. Throw typed domain exceptions with per-field messages and preserve entered form values after any failure.
- Render recognized receipt text with standard Flutter `Text` widgets (never unescaped HTML/WebView). Keep private receipt originals, local SQLite DBs, signing keys, and personal test receipts outside version control. Use synthetic examples in logs and screenshots.
- Define reusable colours, spacing, radii, typography, and Motion `Curves` in `lib/app/theme.dart` (`ColorScheme` + `ThemeExtension`). Target `48 × 48 dp` touch targets, `MediaQuery.textScalerOf(context)` up to `200%`, and `MediaQuery.disableAnimationsOf(context)`.
- Make changes small enough to review independently. For a bug fix, reproduce the failure and run the relevant [regression cases](../08_testing/test_cases.md). Document migrations and `.zip` backup/restore steps with the change.
