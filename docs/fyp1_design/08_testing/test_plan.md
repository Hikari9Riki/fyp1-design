# Verification plan

Use a temporary application directory and a new SQLite database per run. Use fictional student records and keep historical OCR outputs available for comparison. The cases below are planned checks for the integrated system.

| Pass | Method | Evidence |
| --- | --- | --- |
| Calculation rules | Unit tests for date boundaries, sen arithmetic, partial funding and duplicate identity | Inputs, expected and actual values |
| Routes and database | Flask test client, isolated files, two independent connections and injected failed writes | Responses, row counts and balances before and after retries |
| OCR | Labelled examples, local CPU and disconnected network | [Extraction results](../07_ai_pipeline/evaluation_metrics.md) including missing fields and corrections |
| UI | Run the main tasks on a physical phone first, then check narrow and wide layouts, keyboard navigation and enlarged text | Include interruption, camera denial and form recovery |
| Student testing | Follow the [session guide](../02_research/user_research.md) without giving participants the answers | Anonymous observations, denominators and retests |
| Installation | Fresh process, local model setup, restart and restore on each target OS | Exact setup steps, versions, platform and remaining limitations |

Re-run the existing parser tests after changing layout code. Use fresh output paths for benchmarks because the existing runner (`project_versions/p2_rapidocr 2/benchmark.py`) writes its results beside the source. Keep financial assertions independent of OCR variability by also testing fixed draft fixtures.

[Detailed cases](test_cases.md) · [Release checklist](acceptance_criteria.md)
