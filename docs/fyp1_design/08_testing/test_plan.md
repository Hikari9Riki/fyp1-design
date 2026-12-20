# Verification plan

Use a temporary application directory and a new SQLite database per run. Use fictional student records and keep historical OCR outputs available for comparison. The cases below are planned checks for the integrated system.

| Pass | Method | Evidence |
| --- | --- | --- |
| Calculation rules | Unit tests for date boundaries, sen arithmetic, partial funding and duplicate identity | Inputs, expected and actual values |
| Routes and database | Flask test client, isolated files, two independent connections and injected failed writes | Responses, row counts and balances before and after retries |
| OCR and ML extraction | Labelled `hf_test (n=97)`, `campus_ood (n=19)`, and `synthetic_suite (n=9)` on local CPU with disconnected network | [Extraction and ML results](../07_ai_pipeline/evaluation_metrics.md) reporting Accuracy, Precision, Recall, F1, Macro/Micro-F1, ANLS, CER, ECE, latency, and RAM against [promotion gates](../07_ai_pipeline/vlm_finetuning_plan.md#6-model-promotion-gate) |
| UI | Demonstrate the responsive Flask app in a laptop browser at narrow and wide widths. Test keyboard navigation, zoom and interrupted forms. | Record the browser and width for each result. |
| Student testing | Follow the [session guide](../02_research/user_research.md) without giving participants the answers | Anonymous observations, denominators and retests |
| Installation | Fresh process, local model setup, restart and restore on each target OS | Exact setup steps, versions, platform and remaining limitations |

Re-run the existing parser tests after changing layout code. Use fresh output paths for benchmarks because the existing runner (`project_versions/p2_rapidocr 2/benchmark.py`) writes its results beside the source. Keep financial assertions independent of OCR variability by also testing fixed draft fixtures.

## Final Flutter verification

Repeat the financial cases with identical fixtures and substitute phone-local operations for Flask requests. Run F23 in airplane mode with the laptop off. Record the device, OS, model configuration and observed results separately from the FYP1 browser run.

[Detailed cases](test_cases.md) · [Release checklist](acceptance_criteria.md)
