# Implementation conventions

- Keep Flask routes responsible for request parsing and responses. Put financial rules in Python services used by all input methods.
- Name money fields with the suffix `_sen`. Parse decimal text at the boundary and use integer arithmetic for stored amounts. Keep unknown OCR values distinct from zero.
- Use ISO dates for the academic calendar. Store timestamps with a consistent UTC convention. Convert at presentation time.
- Use parameterized SQL, foreign keys and explicit transactions for linked writes. Keep OCR outside a write transaction.
- Use a stable request ID across retries. Return structured field errors and leave entered values available after a failure.
- Escape receipt text in the UI. Keep originals, local databases, model caches, credentials and personal test data outside version control. Use synthetic examples in logs and screenshots.
- Use semantic controls with persistent labels and visible keyboard focus. Define reusable colours and spacing in one local stylesheet.
- Make changes small enough to review independently. For a bug fix, reproduce the failure and run the relevant [regression cases](../08_testing/test_cases.md). Document migrations and restore steps with the change.
