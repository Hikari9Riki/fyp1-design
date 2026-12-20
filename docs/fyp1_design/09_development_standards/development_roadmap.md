# Development sequence

The role split follows report Appendix B (`docs/current_progress/FYP 1.pdf`, p. 31). Ameer leads the main screens, aid and budgeting. Tengku leads the scanner, data model, duplicate checks and system testing. Both review the shared contracts.

| Stage | Work | Evidence before progressing |
| --- | --- | --- |
| Requirements | Confirm the five features, student scenarios, file formats and funding rules | Trace each requirement to a user story and acceptance case |
| Design | Review visual references, connect screen states, agree on the schema and route payloads | Walk through the RM28.50 purchase and RM500 payment using the wireframes |
| Foundation | Create the integrated Flask project, isolate local data and establish term/category creation | A new semester survives restart and has exactly 14 weeks |
| First end-to-end expense | Implement manual entry, shared validation, atomic posting and dashboard aggregation | One purchase updates actual spending once, including after a retry |
| Receipt integration | Connect image and PDF extraction, review, corrections and duplicate detection to the same posting service | Save a corrected receipt offline and block its repeated upload |
| Funding and budget | Complete payments, weekly categories, overspending and rollover | Reconcile the fixture, test boundaries and retry a partial payment |
| Verification | Run [the test plan](../08_testing/test_plan.md), observe student tasks and fix failures | Recorded results and a repeatable demo |
| Documentation | Update the report with final screens, measured results and limitations | Reconcile report §3.6, diagrams and the delivered feature list |

## Transition to the final Flutter application

Use the FYP1 demonstration to validate the five workflows and collect student feedback. Freeze synthetic inputs and expected outcomes for use in both builds. Build the final screens and local services in Flutter and Dart, then verify on-device OCR, offline storage, draft recovery and balance calculations with the laptop switched off. [Architecture handoff](../06_system_architecture/system_architecture.md#implementation-handoff)
