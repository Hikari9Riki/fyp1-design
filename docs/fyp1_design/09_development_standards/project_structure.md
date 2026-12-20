# Where work belongs

Paths in this table start at the FYP1 workspace root.

| Location | Purpose |
| --- | --- |
| docs/current_progress (`docs/current_progress`) | Progress report and academic scope |
| [docs/fyp1_design](../README.md) | Product, design, architecture, evidence and testing decisions |
| assets/receipt_images (`assets/receipt_images`) | Existing scanner inputs and prior output illustrations |
| project_versions/p2_rapidocr 2 (`project_versions/p2_rapidocr 2`) | Baseline Flask scanner, layout tests and benchmark history |
| project_versions/module1 (`project_versions/module1/README.md`) | Separate Android prototype |
| `project_versions/pocketledger_fyp1/` | Proposed destination for the integrated Flask application |

Keep the final Flutter project separate from the Flask prototype. Share design decisions, synthetic examples and expected results across the two implementations.

For FYP1, follow the [planned application tree](../TECHNICAL_DEVELOPMENT_PLAN.md#31-development-directory) when implementation begins. Start with the baseline parser, sample previews and tests. Create a clean instance directory for each development or demonstration environment.

| Proposed app directory | Ownership |
| --- | --- |
| routes/ | Request parsing, validation responses and page rendering |
| services/ | OCR, deduplication, expenses, aid and semester calculations |
| db/migrations/ | Ordered schema revisions and migration checks |
| templates/ and static/ | Shared screens, local assets and interaction behaviour |
| tests/ | Synthetic fixtures and reproducible tests |
| instance/ | Private database, local receipts and model cache |

When a design decision changes, update the relevant requirement and associated test case together. Keep screenshots in the [reference library](../03_design_references/README.md) and evaluation results alongside their research notes.
