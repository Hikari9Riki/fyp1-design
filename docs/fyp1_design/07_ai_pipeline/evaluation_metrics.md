# Receipt evaluation protocol

Start with the saved benchmark (`project_versions/p2_rapidocr 2/RAPIDOCR_RESULTS.md`) and 20 input photos (`assets/receipt_images`). Inputs 10 and 12 have the same bytes. Count that pair once for accuracy and retain both for the duplicate test. Check other near-duplicates by purchase before splitting examples into tuning and held-out sets.

1. Label the printed merchant, date, total in sen, invoice when available, and each item and amount. Mark genuinely unreadable fields explicitly. Keep labels independent of model predictions.
2. Freeze the evaluation set. Store the engine and model versions, CPU, RAM, preprocessing configuration, test date and page count.
3. Measure the raw draft before edits. Separately record the final verified expense and correction time.
4. Report counts and denominators per metric. Break down image and PDF inputs, difficult lighting and multiline layouts.

| Measure | Calculation |
| --- | --- |
| Total or date exact match | Correct normalized values divided by legible labelled fields. Missing predictions count as misses. |
| Item precision and recall | One-to-one matched items divided by predicted and labelled items respectively. Define matching rules before scoring. |
| Arithmetic pass rate | Balanced outputs divided by attempted receipts. Track missing totals separately. |
| Repeat detection | Flagged true repeats divided by verified repeats. Also report distinct purchases wrongly flagged. |
| Speed and memory | Median and p95 time to review plus peak memory. Separate fresh processes from a reused engine. |
| Final recording quality | Correctly confirmed totals and dates divided by attempted tasks. Include abandoned tasks. |

The archived 11/20 arithmetic result includes the repeated input. Keep that original denominator when quoting it. A new deduplicated evaluation needs its own results.
