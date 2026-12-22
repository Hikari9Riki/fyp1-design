# From file to OCR input

Start with the preprocessing design proven in the historical baseline (`project_versions/p2_rapidocr 2/pipeline.py`) and run all image/PDF decoding and enhancement inside a **Flutter background `Isolate`** (`lib/data/ocr/isolate_pipeline.dart`) so the 60 fps UI thread is never blocked and SQLite write locks are never held. Keep parameters configurable during evaluation.

1. Hash the original bytes (SHA-256) for an exact match. Validate the file and dimensions before allocating full pixel buffers (`16 MiB` file cap, up to `5` PDF pages, `25 MP` per decoded image).
2. For an image, normalize EXIF orientation. For PDF, rasterize each page locally on-device (`pdfrx` / `pdfx`) within pixel limits at ~200 DPI. Keep page order and preview links, and flag multiple unrelated receipts for separate import.
3. Measure Laplacian variance on grayscale resized to a maximum side of 1,200 px. The baseline flags scores below 60. Offer a retake and allow correction.
4. Detect a convex four-corner boundary. The existing warp checks area, edge margins and opposite-side ratios. Use the uncropped page when geometry is uncertain.
5. Blend ordinary grayscale and local contrast enhancement equally. The existing CLAHE parameters are 1.5 and an 8 × 8 grid. Compare results with plain grayscale on faded samples.
6. Keep the original, transformation metadata and page index so a selected warning can be traced to the right preview. Release full-resolution working images between PDF pages.

If the scan cannot produce usable text, offer retry or manual entry. No spending is posted by this stage. [Extraction](ocr_extraction.md) · [Fine-tuning plan](vlm_finetuning_plan.md)

### Aspect-preserving scaling for fine-tuned models (v4)

For Track A compact VLM inference and training (`M1`), use aspect-preserving resizing with white padding to `1280×960` (keeping tall thermal receipts unstretched so small decimal digits remain legible). Share the exact same preprocessing configuration between offline dataset preparation and runtime inference; any preprocessing change requires re-scoring on the frozen validation split.
