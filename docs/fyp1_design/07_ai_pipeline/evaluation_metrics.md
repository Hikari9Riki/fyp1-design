# Receipt ML and OCR evaluation protocol

Start with the saved baseline benchmark (`project_versions/p2_rapidocr 2/RAPIDOCR_RESULTS.md`) and 20 input photos (`assets/receipt_images`). Inputs 10 and 12 have the same bytes: count that pair once for extraction accuracy (`n = 19` unique receipts) and retain both for the duplicate test (`n = 20` files). Check all perceptual and purchase-level near-duplicates across every dataset before reporting metrics.

This protocol governs both the baseline rule parser (`M0`) and all fine-tuned candidates from the [fine-tuning plan](vlm_finetuning_plan.md).

## 1. Frozen evaluation benchmarks

| Benchmark ID | Source | Size | Role |
| --- | --- | ---: | --- |
| `val_ft` | Merchant-disjoint 10% slice of `amohseni/receipt_VLM_information_extraction` `train` | `87` | Early stopping, hyperparameter tuning, and temperature calibration only |
| `hf_test` | Official `amohseni/receipt_VLM_information_extraction` `test` split (frozen) | `97` | Held-out Malaysian thermal receipt benchmark (final candidate reporting) |
| `campus_ood` | Local student thermal receipts (private images, redacted IDs) | `19` unique (`20` files) | Out-of-distribution generalization benchmark (`10/12` retained for Tier-A duplicate check) |
| `synthetic_suite` | Controlled edge-case fixtures | `9` | Regression checks (blur, long slip, discrepancy, re-encoded duplicate, adversarial text) |

**Evaluation hygiene:**
1. Freeze ground-truth labels independently of model predictions. Mark genuinely illegible fields as `null` explicitly.
2. Record commit hash, dataset revision/SHA, engine and model weights, quantization precision, CPU/GPU, RAM, preprocessing configuration, test date, seeds, and page count in `evaluation.json`.
3. Measure the **raw draft before student edits** separately from the **post-review confirmed expense** and correction time.
4. Always report exact numerator/denominator counts (`TP`, `FP`, `FN`, `TN`) alongside percentages and break down results by JPG/PNG vs PDF, faded lighting, tilt, and multiline layouts.

## 2. Field normalization and matching rules

Define matching deterministically before running evaluation scripts:

| Field | Normalization | Exact match (`match = 1`) | Partial credit / diagnostic metric |
| --- | --- | --- | --- |
| `total_sen` | Parse decimal via `Decimal` → integer sen | **Strict `0 sen` error** (`pred_sen == gt_sen`) | MAE in sen; `±5 sen` rounding error rate |
| `date` | Canonical Malaysian date → ISO `YYYY-MM-DD` | Exact string equality | Day/month swap error flag (`DD/MM` vs `MM/DD`) |
| `company_name` | `NFKC`, casefold, collapse spaces/punctuation, `SDN. BHD.` → `SDN BHD` | Normalized exact equality | `ANLS ≥ 0.85` (primary IE match); raw `CER` |
| `address` | `NFKC`, casefold, collapse punctuation/whitespace | Normalized exact equality | `ANLS ≥ 0.75` (primary IE match); raw `CER` |
| `invoice_id` | Uppercase alphanumeric only | Exact equality | Containment flag (prefix/branch variance) |
| `items[]` | Normalized description + integer `line_total_sen` | 1-to-1 bipartite matching (Hungarian / greedy best-first): exact `line_total_sen` **and** description similarity `≥ 0.80` | Secondary diagnostic tier at similarity `≥ 0.50` for abbreviated POS names |

## 3. Confusion counts and ML metric formulas

### 3.1 Slot-level information extraction confusion counts

For every evaluated receipt and field slot `f`:

- **True Positive (`TP`):** ground truth is non-null, prediction is non-null, and `match(pred, gt) = 1`.
- **False Positive (`FP`):** prediction is non-null while ground truth is null (*hallucination*), **or** prediction is non-null with `match(pred, gt) = 0` (*wrong value*).
- **False Negative (`FN`):** ground truth is non-null while prediction is null (*miss / abstention*), **or** prediction is non-null with `match(pred, gt) = 0`.
- **True Negative (`TN`):** ground truth is null / unprinted and prediction is null (*correct abstention*).

*(Note: A wrong non-null prediction on a non-null field counts as one `FP` and one `FN`, so Precision penalizes hallucinations and errors while Recall penalizes misses and errors.)*

### 3.2 Precision, Recall, F1-score, Macro-F1, and Micro-F1

$$\text{Precision}_f = \frac{TP_f}{TP_f + FP_f}$$

$$\text{Recall}_f = \frac{TP_f}{TP_f + FN_f}$$

$$\text{F1}_f = \frac{2 \cdot \text{Precision}_f \cdot \text{Recall}_f}{\text{Precision}_f + \text{Recall}_f} = \frac{2\,TP_f}{2\,TP_f + FP_f + FN_f}$$

$$\text{Macro-F1} = \frac{1}{|F|} \sum_{f \in F} \text{F1}_f \qquad \text{Micro-F1} = \frac{2 \sum_f TP_f}{2 \sum_f TP_f + \sum_f FP_f + \sum_f FN_f}$$

Report **Ledger-Critical Macro-F1** across `F_ledger = {company_name, date, total_sen}` separately from `All-4 VLM Macro-F1` (`{company, date, address, total}` on `hf_test`), because student accounting depends most heavily on merchant, date, and exact total.

### 3.3 Exact-Match Accuracy and joint document accuracy

$$\text{Accuracy}_f = \frac{TP_f + TN_f}{TP_f + FP_f + FN_f + TN_f}$$

- **Exact-Match Accuracy (legible fields):** `correct normalized predictions / legible ground-truth fields` (missing predictions count as misses).
- **Ledger-Critical Joint Accuracy:** fraction of receipts where `company_name`, `date`, **and** `total_sen` are simultaneously correct.
- **All-4 VLM Exact-Match Accuracy:** fraction of `hf_test` receipts where `company`, `date`, `address`, **and** `total` are all simultaneously exact matches.

### 3.4 Character Error Rate (`CER`) and Average Normalized Levenshtein Similarity (`ANLS`)

$$\text{CER} = \frac{S + D + I}{N_{\text{chars}}}$$

where `S`, `D`, `I` are character substitutions, deletions, and insertions and `N_chars` is the ground-truth character count.

$$\text{NLS}(p, g) = 1 - \frac{\text{Levenshtein}(p, g)}{\max(|p|, |g|)}, \qquad \text{ANLS} = \frac{1}{N} \sum_{i=1}^{N} \begin{cases} \text{NLS}(p_i, g_i) & \text{if } \text{NLS}(p_i, g_i) \ge \tau \\ 0 & \text{otherwise} \end{cases}$$

Use threshold `τ = 0.5` for standard ANLS reporting (matching DocVQA/SROIE literature) alongside the stricter `0.85` / `0.75` match gates in Section 2.

### 3.5 Confidence calibration (`ECE`)

Partition predictions into `M = 10` equal-width confidence bins `B_m`:

$$\text{ECE} = \sum_{m=1}^{M} \frac{|B_m|}{N} \left|\,\text{acc}(B_m) - \text{conf}(B_m)\,\right|$$

Low `ECE` (`≤ 0.08`) ensures that calibrated probabilities accurately drive Review warning badges (`Check this amount`) rather than giving false assurance on misread totals.

## 4. Operational, duplicate, and accounting metrics

| Measure | Calculation | Target / gate |
| --- | --- | --- |
| Arithmetic pass rate | Receipts passing full reconciliation ([validation rules](receipt_validation.md)) ÷ attempted receipts (report missing totals separately) | Diagnostic; never substitute for exact `total_sen` |
| Duplicate detection (Tiers A/B/C) | Precision, Recall, and F1 on verified repeats (`TP / (TP + FP)`, `TP / (TP + FN)`); track distinct purchases wrongly flagged | `1.00` Tier-A recall; `0` false hard-blocks on distinct purchases |
| On-device Android & offline batch latency | Warm scan `p50`/`p95` on target Android phone in airplane mode (`Isolate` + `ONNX Runtime Mobile`), plus offline Python batch CPU latency (`ml/`) | **Mobile:** `p50 ≤ 3.5 s`, `p95 ≤ 6.0 s` · **Desktop batch:** `p50 ≤ 5.0 s`, `p95 ≤ 8.0 s` |
| Memory & artifact size | On-device mobile memory delta (`MB`), offline batch peak RSS (`MB`), and bundled model disk footprint (`MB`) | **Mobile delta:** `≤ 350 MB`, `M2` head `< 50 MB` · **Desktop RSS:** `≤ 1,024 MB` |
| Post-review recording quality | Correctly confirmed totals and dates ÷ attempted student tasks (including abandoned drafts) | `≥ 98%` after human Review |

## 5. Standardized model comparison table and target release gates

Fill this template after running each candidate on the frozen splits. Do not replace placeholder dashes with estimates.

| Model | Split | `total_sen` Exact Acc / F1 | `date` Exact F1 | `company` ANLS / F1 | `address` ANLS | Ledger-Critical Macro-F1 | All-4 Joint Acc | `items[]` F1 (`≥0.80`) | `ECE` | `p50` / `p95` CPU (s) | Peak RSS (MB) | Disk (MB) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Target gate** | `hf_test (n=97)` | **`≥ 0.92`** | **`≥ 0.95`** | **`≥ 0.90`** | `≥ 0.85` | **`> M0`** | `≥ 0.80` | *(N/A on HF)* | `≤ 0.08` | `≤ 5.0 / ≤ 8.0` | `≤ 1,024` | `≤ 300` |
| **Target gate** | `campus_ood (n=19)` | **`≥ 0.85`** | **`≥ 0.95`** | **`≥ 0.90`** | *(optional)* | **`> M0`** | *(N/A)* | **`≥ M0`** | `≤ 0.10` | `≤ 5.0 / ≤ 8.0` | `≤ 1,024` | `≤ 300` |
| `M0` RapidOCR + Rules | `hf_test (n=97)` | — | — | — | — | — | — | N/A | — | — | — | `~20` |
| `M0` RapidOCR + Rules | `campus_ood (n=19)` | — | — | — | — | — | N/A | — | — | — | — | `~20` |
| `M1` Compact VLM (ONNX INT8) | `hf_test (n=97)` | — | — | — | — | — | — | N/A | — | — | — | — |
| `M1` Compact VLM (ONNX INT8) | `campus_ood (n=19)` | — | — | — | — | — | N/A | N/A | — | — | — | — |
| `M2` Hybrid + Selective M1 | `hf_test (n=97)` | — | — | — | — | — | — | N/A | — | — | — | — |
| `M2` Hybrid + Selective M1 | `campus_ood (n=19)` | — | — | — | — | — | N/A | — | — | — | — | — |
| `Teacher` Qwen2.5-VL-3B QLoRA | `hf_test (n=97)` | — | — | — | — | — | — | N/A | — | GPU only | GPU only | GPU only |

*(Note: Historical `campus_ood` rule-parser baseline measurements from `reports/EVALUATION.md` — `16/20` combined exact total, `3/7` unseen held-out merchant total, `87.2%` item F1 at similarity `≥ 0.45`, `8,801 ms` median latency — serve as pre-v4 reference context only and must be re-scored under the exact Section 2 matching thresholds alongside `M1` and `M2`.)*

The archived `11/20` RapidOCR v2 arithmetic result includes the repeated input (`10`/`12`). Keep that original denominator when quoting it. A new deduplicated evaluation reports its own counts.

[Fine-tuning plan](vlm_finetuning_plan.md) · [OCR extraction](ocr_extraction.md) · [Test cases](../08_testing/test_cases.md)
