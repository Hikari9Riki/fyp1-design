# PocketLedger AI

## Phase 1 · FYP1 system design

PocketLedger AI helps Malaysian university students track irregular funding and spending across a 14-week semester. FYP1 demonstrates all five features in a local Flask web prototype. The final product is a standalone Flutter mobile app with on-device OCR and storage. Both stages use a mobile-first consumer design with concise student language, a Home spending donut chart, smooth `100dvh` app-shell scrolling and M3 motion. See the [two-stage architecture](docs/fyp1_design/06_system_architecture/system_architecture.md) and the [v3 visual UX review](docs/fyp1_design/02_research/post_prototype_ux_review.md).

[Open the design index](docs/fyp1_design/README.md) · [View the five-feature brief](docs/fyp1_design/5%20features%20for%20fyp1.jpg)

| Core feature | Design goal |
| --- | --- |
| Offline receipt scanner | Extract merchant, date, items and totals from JPG, PNG or PDF receipts. |
| Editable receipts and manual entry | Review uncertain fields and record campus purchases without a receipt. |
| Duplicate detection | Check the original file and corrected purchase details before saving. |
| Student funding aid | Show pending payments separately from received funds. |
| Smart semester budget | Compare planned and actual spending over 14 weeks and carry unused funds forward. |

### Review the design

- [Requirements and student journeys](docs/fyp1_design/DESIGN_REQUIREMENTS.md)
- [Research and scanner findings](docs/fyp1_design/02_research/README.md)
- [Initial wireframes](docs/fyp1_design/05_user_experience/wireframes/README.md)
- [Technical development plan](docs/fyp1_design/TECHNICAL_DEVELOPMENT_PLAN.md)
- [Receipt AI fine-tuning and ML evaluation](docs/fyp1_design/07_ai_pipeline/vlm_finetuning_plan.md)
- [Proposed acceptance checks](docs/fyp1_design/08_testing/acceptance_criteria.md)

This milestone covers design and planning. Student testing and integrated verification are pending. References to the local progress report, experimental source code and receipt datasets appear as workspace paths. The design documents and feature image are included here.
