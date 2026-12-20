# Engineering evidence and next experiments

Use RapidOCR v2 (`project_versions/p2_rapidocr 2/README.md`) as the reference implementation. It shares the required Flask and CPU OCR stack. The screenshot previews, row grouping and parser are reusable. Its two upload paths can write directly to staging. The integrated workflow needs a draft step on both paths. Current controller (`project_versions/p2_rapidocr 2/app.py`)

| Question | Comparison | Decision rule |
| --- | --- | --- |
| Does preprocessing help faded print? | Evaluate original grayscale and current CLAHE blend on the same labelled receipts. | Compare exact total/date matches, item recall and latency by lighting condition. Inspect new failures before changing the default. |
| Should we cap resolution? | Compare the hosted experiment's size limits (`project_versions/p2_rapidocr_host_test/pipeline.py`) with the local pipeline on long receipts. | Record peak memory and misread totals. Reject changes that hide small amounts in long receipts. |
| Can PDF input use the same review form? | Render one-page and multipage examples locally. Compare extracted totals and page references with the original. | Require correct page previews, one final expense per document and clear recovery for unreadable pages. |
| Does manual entry collide with a scanned copy? | Enter the same purchase through both routes, then try two distinct meals with identical prices. | Require a warning for the match, one debit for repeated evidence and an explicit review path for a distinct purchase. |
| Do fine-tuned extractors generalize better to unseen Malaysian merchants than rules? | Benchmark `M0` (RapidOCR + rules), `M1` (fine-tuned `Florence-2-base` / `Donut-base` ONNX INT8), and `M2` (hybrid RapidOCR + box classifier + selective `M1` fallback) trained on [amohseni/receipt_VLM_information_extraction](https://huggingface.co/datasets/amohseni/receipt_VLM_information_extraction) (`870` train / `97` test) across frozen `hf_test (n=97)` and `campus_ood (n=19)`. | Promote only if Ledger-Critical Macro-F1 and `total_sen` exact-match F1 improve on both splits while meeting `p50 ≤ 5.0 s` offline CPU latency and `≤ 1,024 MB` RSS. See the [fine-tuning plan](../07_ai_pipeline/vlm_finetuning_plan.md). |

Keep the [historical results](README.md) as a baseline. Record the commit or snapshot, machine, input IDs, OCR version, preprocessing settings, labels and timing method for every comparison. [Evaluation protocol](../07_ai_pipeline/evaluation_metrics.md) · [Fine-tuning plan](../07_ai_pipeline/vlm_finetuning_plan.md)
