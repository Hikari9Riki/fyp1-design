# Type, money and student microcopy

Use bundled local/system sans-serif fonts for instant offline startup. Define sizes in logical **`sp`** so Flutter scales cleanly via `MediaQuery.textScalerOf(context)` up to `200%`.

## Type scale

| Use | Size / line height | Weight |
| --- | --- | --- |
| Available amount | 32 / 40 | 700 |
| Donut centre KPI | 22 / 28 | 700 |
| Screen title | 24 / 32 | 650 |
| Section or category total | 18 / 26 | 600 |
| Body, fields and actions | 16 / 24 | 400 or 600 |
| Dates, status and hints | 14 / 20 | 400 or 500 |

- Format amounts as **RM1,421.50** using `FontFeature.tabularFigures()`. Right-align numeric columns. Label a shortfall plainly, for example “RM12.30 over”.
- Use **28 Oct 2026** (or **28 Oct** inside the active semester card). Pair **Week 4** with **26 Oct – 1 Nov**.
- Allow long merchant names to wrap. Keep the currency and amount together. Test 200% text zoom.
- Use persistent field labels. Place concise validation text directly beneath the affected field.

## Consumer language and word budgets (v3)

Every visible string must speak the student's language, not the developer's. See the [v3 copy rewrites](../02_research/post_prototype_ux_review.md#developer-to-student-microcopy).

| Element | Word budget | Rule |
| --- | --- | --- |
| Screen title | 1–3 words | No paragraph subtitles underneath screen titles. |
| Buttons | 1–3 words | Action-first verbs: `Scan receipt`, `Save`, `Mark received`, `Add manually`. |
| Status badges | 1–2 words | `Draft`, `Pending`, `Received`, `Closed`, `Over plan`. |
| Field hints | ≤ 8 words | Omit when the label and placeholder are self-evident. |
| Row metadata | 2 compact tokens | Date + category or source: `28 Oct · Receipt`. |

### Strictly excluded from student UI

Never show CLI commands (`flutter run`, `python app.py`), framework or engine names (`Flutter`, `Dart`, `Flask`, `OpenCV`, `RapidOCR`, `ML Kit`, `sqflite`, `PyMuPDF`, `SQLite`, `ONNX`), cryptographic hashes (`SHA-256`), database revision numbers (`Revision 2`), raw blur floats (`Sharpness: 42.1`), or prototype/deployment banners inside application views. Place technical notes exclusively in `README.md`.
