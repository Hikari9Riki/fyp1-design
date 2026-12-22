# Student usability session

**Status** · Proposed study. The design folder contains no completed student survey results.

Recruit students who rely on different funding schedules and purchase methods. Run the FYP1 usability session directly on a **physical Android phone with the standalone offline Flutter app in airplane mode**, including camera permission denial fallback and recovery after switching apps (plus a split-screen or tablet check if available). Use fictional financial data throughout. Record a participant code, the app version, device model/width (`dp`) and whether help was needed. Ask the participant to think aloud. Keep the expected outcomes below for the observer.

| Task prompt | What to observe |
| --- | --- |
| How much can you spend today? What money are you still waiting for? | RM950 available, RM2,000 pending. Record any confusion with the RM1,050 remaining plan. |
| The café receipt shows RM28.50. Record it as Food. | Does the participant check the source and correct the draft? When do they expect the balance to change? |
| You found a second copy. Check whether you already entered it. | The participant recognizes the existing expense. RM921.50 remains available. |
| RM500 of the PTPTN payment arrived. Update your records. | RM1,421.50 is available and RM1,500 is pending. Look for accidental creation of a second aid record. |
| The amount you just saved was RM26.50. Correct it. | Start this separate task from the RM921.50 balance after the original RM28.50 expense. Observe one updated purchase and RM923.50 remaining. |
| You bought lunch at a stall with no receipt. Find where to record it. | Observe whether they open the camera, find manual entry directly or hesitate. |

[Starting amounts](../DESIGN_REQUIREMENTS.md) · [Wireframes](../05_user_experience/wireframes/README.md)

## How to record a session

Use one row per attempt. Record the outcome as independent, assisted or incomplete. Quote what was misunderstood and avoid collecting account numbers or personal receipts.

| Session and version | Task | Outcome and time | Observed behaviour | Proposed change | Retest result |
| --- | --- | --- | --- | --- | --- |
| Example only | Balance | Assisted | Participant read the plan as cash | Move “Available now” above allocations | Pending |

Report counts with denominators. Prioritize errors that change financial records or cause a student to misread available money. Repeat the affected task with the revised screen.
