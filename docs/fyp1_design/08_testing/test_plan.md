# Verification plan

Use a temporary application directory and a new SQLite database per run. Use fictional student records and keep historical OCR outputs available for comparison. The cases below are planned checks for the integrated system.

| Pass | Method | Evidence |
| --- | --- | --- |
| Calculation rules | Pure Dart unit tests (`flutter test`) for date boundaries, 64-bit `int` sen arithmetic, partial funding and duplicate identity | Inputs, expected and actual values |
| Services and SQLite | `sqflite_common_ffi` tests with isolated temp DBs, simulated failed writes, duplicate races and rapid double-taps | Results, exceptions, row counts and balances before and after retries |
| OCR and ML extraction | Offline desktop batch evaluation (`ml/`) on `hf_test (n=97)`, `campus_ood (n=19)` and `synthetic_suite (n=9)` **plus** on-device Android airplane-mode parity, latency and memory tests | [Extraction and ML results](../07_ai_pipeline/evaluation_metrics.md) against [promotion gates](../07_ai_pipeline/vlm_finetuning_plan.md#6-model-promotion-gate) |
| Flutter UI & adaptive layout | Widget tests (`flutter test`) and physical-device `integration_test` at `360 dp` phone, `>= 600 dp` split-screen/tablet, `200%` text scaling, reduced motion, camera permission denial and background/resume recovery | Device model, OS version, viewport width (`dp`) and screenshots |
| Student testing | Follow the [session guide](../02_research/user_research.md) on a physical phone in airplane mode without giving participants the answers | Anonymous observations, denominators and retests |
| Offline APK installation | Release APK install, cold start in airplane mode, bundled ONNX/OCR asset checks, force-close restart and `.zip` backup/restore | Exact build command, APK size, device model and remaining limitations |

Re-run existing parser regression tests whenever extraction code changes. Keep financial assertions independent of OCR variability by also testing fixed `schema_version = 1` draft fixtures. (Historical reference runner: `project_versions/p2_rapidocr 2/benchmark.py`.)

## FYP1 standalone mobile verification (`F1–F24`)

Execute **all 24 acceptance cases (`F1–F24`)** directly on the standalone Flutter mobile application — including airplane-mode physical-phone verification with the laptop switched off (`F18`, `F23`) and adaptive layout / lifecycle resilience (`F24`). Record device model, Android/iOS version, bundled model version, and observed timings alongside every run.

[Detailed cases](test_cases.md) · [Release checklist](acceptance_criteria.md)
