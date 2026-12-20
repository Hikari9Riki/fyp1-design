# PocketLedger AI · Designing for student routines

**FYP1 design review · 20 December 2026 · Proposed changes for discussion**

The first prototype should answer three questions quickly. **What balance have I recorded? What changed after this purchase? Can I fix a mistake?** Start with one café purchase, follow it through the budget and let the student correct it. This tests the value of all five features before investing in visual polish.

[Decisions](#decisions-before-implementation) · [Calendar](#how-the-break-affects-the-budget) · [Device layouts](#device-and-layout-decisions) · [Motivation](#what-could-keep-students-engaged) · [Study plan](#how-to-test-the-recommendations)

## Decisions before implementation

| Decision for the team | Recommended FYP1 default | What changes if the answer differs |
| --- | --- | --- |
| Must the demonstration run independently on a physical phone? | Demonstrate the local Flask app on a laptop. Design the same tasks for narrow windows. | A phone that works away from the laptop needs its own runtime and storage. Decide this before committing to a camera-first flow. |
| Does “14 weeks” mean 14 budget weeks or 14 IIUM teaching weeks? | Keep 14 consecutive budget weeks with visible start and end dates. Include spending through any break inside the window. | Exact teaching-week alignment requires a calendar mapping, a break-spending rule and a different date constraint. |
| What happens when two genuine purchases have identical merchant, date and total? | Block identical files and repeated saves. For a possible match, show both records and require explicit evidence before a second entry. | Confirm with the supervisor whether the MVP permits a reviewed exception. Under strict blocking, show the matched expense and offer correction or cancellation. |
| Can students correct a saved expense? | Propose **Edit expense** during an open term. Recheck duplicates and show the balance change before confirmation. | This extends the report's pre-save review. If deferred, demonstrate only pre-save correction and document the limitation. |

The first two decisions affect architecture and the meaning of every budget figure. The other two affect data integrity and the scope of the ledger. Typography, icon choices and colour preferences can be tested with the existing draft palette.

## What the current design misses

The [current sketches](../05_user_experience/wireframes/README.md) already show pending funding, review and duplicate detection. The [screen list](../DESIGN_REQUIREMENTS.md) covers more states than the sketches demonstrate. Close these gaps in order.

| Priority | Gap in the current flow | Next design change | How to tell it works |
| --- | --- | --- | --- |
| First | “Available now” may imply a verified bank balance or daily allowance. Purchases can be missing. | Show **Recorded balance**, a link to the calculation, the latest recorded purchase date and pending aid separately. | A student identifies RM950 and can explain why it may differ from their bank or wallet. |
| First | A camera action assumes the receipt is on the same device as the app. | Start a test with a photo on a student's phone and the app on a laptop. Always offer manual entry. | The student can complete the purchase using an available input method. Measure transfer time separately. |
| First | There is no first-run sketch for a student who has money already or is waiting for aid. | Let them confirm the term window, enter an opening amount once, choose editable categories and begin logging. | A student can start with RM0, a pending payment or pre-existing cash without duplicating funds. |
| First | The confirmation design ends at a successful save. | Prototype a wrong amount spotted immediately afterwards and a genuine repeat meal. | A mistake can be resolved or clearly explained without silently changing totals. |
| Next | The dashboard mixes a week heading with semester-wide amounts. | Label each block **This week** or **Whole plan**. Show the selected dates beside weekly values. | A student finds this week's Food spending without quoting the term total. |
| Next | A blank week can suggest zero spending even if the student stopped logging. | Show **No entries recorded** and an optional backdated entry action. Resume drafts after interruption. | A returning student knows the record may be incomplete and can restart immediately. |
| Next | There is no response to reviewing money in a shared lecture room. | Test a **Hide amounts** control covering totals, rows, chart labels and receipt previews. | Students can predict what will be concealed. Explain that masking is only a display preference. |

### How the break affects the budget

The project currently defines 14 consecutive seven-day periods. IIUM's Semester I 2026/27 calendar for Gombak, Kuantan and Pagoh lists seven lecture weeks beginning 28 September, a break from 14 through 22 November, then seven lecture weeks beginning 23 November and ending 8 January. The published calendar excludes Medicine and Dentistry. [IIUM academic calendar, p. 1](https://engine.iium.edu.my/cive/wp-content/uploads/2026/02/Academic-Calendar-2026-2027-Gombak-Kuantan-Pagoh-Campus-527th-Senate-Meeting-19-Dec2025.pdf#page=1) · [Academic Management and Admission Division](https://division.iium.edu.my/amad/academic-calendar/)

| Date | Continuous plan starting 28 Sep 2026 | Academic schedule |
| --- | --- | --- |
| 14 Nov | Budget week 7 | Break begins |
| 16–22 Nov | Budget week 8 | Break continues |
| 23 Nov | Budget week 9 | Teaching week 8 starts |
| 28 Dec–3 Jan | Budget week 14 | Includes teaching week 13 |
| 4–8 Jan | Outside this 98-day plan | Teaching week 14 |

**The break does not have to pause the budget.** If the student spends RM7.50 on 16 November, include it once in week 8. A Friday lecture ending and a Saturday break starting can occur within one budget week.

For setup, show **14-week plan · 28 Sep 2026 – 3 Jan 2027** before saving. If the student chooses 5 October instead, the plan ends on 10 January and misses the first academic week. The latter is the date range used in the [current example](../DESIGN_REQUIREMENTS.md). Either choice needs a clear message for dates outside the plan. Offer to select another plan and preserve the entered values.

If the team needs exact teaching-week reporting, keep elapsed spending dates and academic labels separate. Give break dates an explicit group, include them in term spending once, and decide whether they have a dedicated allocation or draw on the same category limits. Reconcile all groups with the term total. Revise the 98-day constraint, week calculation and boundary tests together. Simply pausing the week counter leaves break expenses ambiguous. [Current budget rules](../06_system_architecture/business_logic.md) · [Initial schema](../TECHNICAL_DEVELOPMENT_PLAN.md#71-proposed-initial-sql-migration)

## Evidence from Malaysian students and campuses

**Phones are an important design context.** Malaysia's 2025 ICT survey reports mobile phone use by 99.6% of individuals and computer use by 81.5%. These population figures cannot establish IIUM students' preferred budgeting device, smartphone OS, personal laptop ownership or access during a campus purchase. Ask where the receipt lives and where the student expects to log it. [Department of Statistics Malaysia, 2025 survey](https://www.dosm.gov.my/portal-main/release-content/ict-use-and-access-by-individuals-and-households-survey-report-2025)

**Manual entry deserves equal visibility.** PayNet recorded 58.7 million digital transactions across 44 participating universities in 2025. The programme covers multiple channels, including DuitNow QR, MyDebit, FPX and JomPAY. The count cannot tell us how many purchases lacked receipts. It makes a QR-only stall a credible test scenario. Give **Add manually** and **Upload receipt** equal prominence on the first screen. [PayNet Digital Campus 4.0, February 2026](https://paynet.my/about-us/media-centre/press-release/paynet-digital-campus-40-sets-new-record-with-58-million-digital-transactions-across-malaysian-universities.html)

**A low food bill can have several meanings.** A 2019 study of 307 respondents across six faculties at IIUM Kuantan found food insecurity in 54.4% of that sample. This finding is campus- and time-specific. Avoid treating lower food spending as inherently successful. Report the amount accurately, offer a way to inspect it and let the student decide what it means. [Mohd Abu Bakar et al., Malaysian Journal of Nutrition](https://irep.iium.edu.my/73741/)

**Personal progress is a better first experiment than peer rankings.** In a convenience sample of 170 Malaysian university students, respondents identified peer spending pressure among the reasons for financial difficulty. This descriptive survey offers context for a design hypothesis. Compare the student's own plan and purchases privately. Test whether comparison with others would add pressure. [Malaysian university student survey, e-Academia Journal](https://journal.uitm.edu.my/index.php/e-AJ/article/view/8895)

## Device and layout decisions

### What works on which device

The proposed integrated app binds to the laptop's loopback address. Opening localhost on a phone addresses the phone itself. The earlier scanner in `project_versions/p2_rapidocr 2/app.py` listens on all interfaces, which is a different configuration from the proposed local-only build. A live camera also requires a supported browser, permission and a secure context. Ordinary HTTP on a laptop's LAN address can fail that check. [Flask quickstart](https://flask.palletsprojects.com/en/stable/quickstart/#externally-visible-server) · [MDN camera access](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) · [File capture behaviour](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture)

| Option | Student experience | Decision |
| --- | --- | --- |
| Laptop-local Flask | Upload a file already on the laptop, transfer a photo, use a supported webcam or enter the purchase manually. | Recommended for the report-aligned MVP. Include the transfer step in the demonstration. |
| Phone browser connected to laptop | A physical phone can capture on supported setups while the laptop runs the service. | Separate deployment option requiring deliberate pairing, access control, secure transport and a reachable host. The laptop remains necessary. |
| Standalone Android | Capture and retain the ledger on the phone while away from the laptop. | Reassess the existing Capacitor/ML Kit prototype and the report's RapidOCR requirement. Validate OCR parity and local persistence before promising this experience. |

A narrow browser test answers a layout question. A disconnected phone test answers a deployment question. Record the results separately.

### Adaptive screen plan

Use available space to select the layout. The widths below are prototype checks. Preserve the selected purchase, edits, document page and focus as the window changes. [Android adaptive layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts)

| Context | Primary layout | Test under pressure |
| --- | --- | --- |
| 320–390 CSS px | One column. Four named destinations along the bottom. Put **Add expense** above the navigation with visible scan and manual choices. | Can users type a decimal amount, read the error and reach Save with the keyboard open? |
| 600–899 CSS px or split window | Keep the active form visible. Use an expandable original or a short preview above the selected field. | Rotate or resize mid-edit. Restore the same field, image page and draft. |
| 900–1440 CSS px | Use two review panes when both have room. Put receipt evidence beside editable fields and show the weekly chart above a category table. | Test a 1366 × 768 laptop, keyboard-only correction, enlarged text and a long supermarket receipt. |

On compact screens, use a week selector and labelled bars for the selected week. Offer all 14 weeks as a vertical list with dates and RM values. On a laptop, show a common scale and a keyboard-accessible table. Label future periods **Upcoming**. Mark a partial current week with its as-of date. Preserve overages in text even if the bar reaches its full width. [UK Government Analysis Function chart guidance](https://analysisfunction.civilservice.gov.uk/policy-store/data-visualisation-charts/)

### Accessibility checks for the first prototype

- Reflow ordinary content at 320 CSS px. Let receipt images zoom independently. Use the existing 44 × 44 CSS px touch goal. WCAG's AA minimum is 24 × 24 CSS px with defined exceptions. [Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) · [Target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- Keep focus visible above the bottom bar and browser keyboard. Announce scan completion, errors and changed totals through programmatic status text. Pair icons with words. [Focus visibility](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) · [Status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)
- Use a final review of consequential changes such as rollover. Preserve other answers when editing a field. Validate in context and let students correct the amount. [W3C error prevention](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html) · [GOV.UK check answers pattern](https://design-system.service.gov.uk/patterns/check-answers/)
- Try English and Bahasa Melayu labels with students, including longer terms such as **Belum diterima** and **Sudah diterima**. Ask participants to paraphrase each. A full bilingual release remains a scope decision.

## What could keep students engaged

**Design for a useful return visit.** A student should be able to enter lunch quickly, understand the change and come back after a busy week without clearing a backlog. The strongest motivation hypotheses for this product are control over the plan, confidence in the numbers and easy recovery from a lapse.

| Research | Design implication | Guardrail |
| --- | --- | --- |
| Self-determination theory connects autonomy, competence and relatedness with motivation. [Center for Self-Determination Theory](https://selfdeterminationtheory.org/theory/) | Let students choose categories and goals. Show the effect of one action immediately. Use familiar campus examples. | These are hypotheses for this product. Students should be able to skip guidance and keep records private. |
| A meta-analysis of 138 randomized studies with 19,951 participants found that monitoring progress improved goal attainment on average, with a standardized effect of 0.40. [Harkin et al.](https://pubmed.ncbi.nlm.nih.gov/26479070/) | Put spending beside the student's chosen plan, with a direct route to the contributing purchases. | The studies covered multiple domains. The result cannot predict savings in ringgit. |
| A self-tracking study surveyed 99 finance trackers alongside activity and location trackers. It described lapses including forgetting and deliberate pauses. [Epstein et al.](https://courses.cs.washington.edu/courses/cse440/20wi/assets/readings/PersonalInformatics-Epstein2015.pdf) | Preserve drafts and offer “Add an earlier expense” or “Continue today”. | Some days involve no purchases. Avoid treating silence as a missed obligation. |
| Seven studies found that highlighting intact versus broken streaks affected subsequent engagement. Repairing a streak reduced the difference. [Silverman and Barasch](https://academic.oup.com/jcr/article/49/6/1095/6623414) | Prefer a record of completed reviews or a useful next action over a daily streak. | Logging unnecessary transactions to preserve a streak would undermine the ledger. |
| Six studies linked financial shame with withdrawal from financial tasks. [Gladstone et al.](https://www.colorado.edu/business/faculty-research/2021/11/03/financial-shame-spirals-how-shame-intensifies-financial-hardship) | State any overage plainly and offer a recovery action. | Test wording with students under different levels of financial pressure. |

### What app studies actually support

An Austrian randomized study found that adolescents using a budget app reported checking their account balance more often. A 27-week intervention in Peru combined a diary app with visits and text messages. It improved literacy and price knowledge but found no effect on saving probability or deposits. These populations and interventions differ from IIUM. For FYP1, measure correct interpretation, time saved, ability to recover and voluntary return. A claim about improved financial outcomes would require separate evidence. [Austrian trial](https://research.wu.ac.at/en/publications/smart-tools-a-randomized-controlled-trial-on-the-impact-of-three--6/) · [Peruvian financial diaries trial](https://www.sciencedirect.com/science/article/pii/S0167268123002950)

### Suggested language and interactions

| Moment | Suggested text | Immediate action |
| --- | --- | --- |
| No income received yet | “RM0.00 recorded. RM2,000.00 is still pending.” | Record money received |
| New manual lunch | “RM7.50 saved under Food.” | View expense |
| Returned after several days | “Last recorded purchase · 28 Oct. One draft is waiting.” | Resume draft / Add expense |
| Spending exceeds the plan | “Food is RM12.30 over this week's plan.” | View purchases |
| Likely duplicate | “A RM7.50 purchase at this stall was saved today.” | Compare details |
| Partial aid received | “RM500.00 received. RM1,500.00 still pending.” | View payment history |
| OCR has missed a total | “Enter the total printed on page 2.” | Show page 2 |

Only show a waiting draft when one exists. Avoid inferring financial distress, praising skipped meals or awarding badges for spending less. Keep automated alerts, forecasts and safe-to-spend estimates in the later scope.

## A stronger first prototype

### Home at a glance

Use the [shared example](../DESIGN_REQUIREMENTS.md). An allocation of RM1,400 can exceed the RM1,300 recorded as opening and received money. That explains why the remaining plan can be larger than the recorded balance. A plan is a student-selected target. The recorded balance depends on what has been entered.

```text
Semester 1                 Budget week 4 of 14
26 Oct – 1 Nov 2026                     [Hide]

Recorded balance                     RM950.00
From your entries                [How it adds up]
Pending PTPTN                      RM2,000.00

[ Add manually ]             [ Upload receipt ]

Whole plan
RM350.00 recorded of RM1,400.00 planned
RM1,050.00 remaining in plan     [View budget]

This week · 26 Oct – 1 Nov
[View spending by category]

Home        Expenses        Budget       Funding
```

Expand **How it adds up** to show RM100 opening + RM1,200 received − RM350 expenses = RM950. Show the latest entry date when known. A first-term starting amount needs a one-time rule so a student cannot include the same scholarship in both the opening amount and funding. The existing fixture gives only term-wide spending. Use a dated ledger before drawing weekly values.

### Receipt review grounded in the prototype

I re-counted the archived v2 benchmark rows and compared the bytes of the input images. Inputs 10 and 12 are identical. Removing input 12 leaves **19 byte-distinct inputs**, including 10 arithmetic passes. Seven of those ten have other flags, some for optional information. Three inputs lack a total. The median time from the stored rows after this exclusion is 6.224 seconds per fresh worker. Distinct files can still show the same purchase. These counts describe an existing run and provide no field-level accuracy estimate. [Original benchmark summary](README.md#what-the-existing-scanner-tests-tell-us)

Reproduction in the full workspace uses `project_versions/p2_rapidocr 2/benchmark.json` and `assets/receipt_images/input*.jpg`. Group file bytes by SHA-256, keep the first input number per hash, then count `receipt.audit.passed`, nonempty `receipt.audit.flags` among passes and null `receipt.summary.total`. Take the median of `latency_ms` for retained rows.

| Example | Review behaviour to prototype |
| --- | --- |
| Input 16 balances despite an incorrect subtotal | Highlight the subtotal next to the original. Show the reason even when the item sum matches. |
| Input 20 reads RM91.75 for a printed RM97.75 | Put the printed total next to the editable value. Show the RM6.00 difference when corrected. |
| Inputs 2, 17 and 18 lack totals | Present a blank amount with a visible label. Preserve other extracted fields. |
| Inputs 10 and 12 share bytes | Reopen the existing draft or linked expense without repeating OCR. |

Use **Needs a value** for a required missing field, **Check this amount** for contradictory evidence and **Optional details** for missing registration data. Prioritize merchant, date, category and total in the form. A successful arithmetic check alone should never create spending. [Microsoft HAX correction guidance](https://www.microsoft.com/en-us/haxtoolkit/guideline/support-efficient-correction/)

### Three implementation details that change trust

1. **Draft versus saved.** Both existing Flask upload paths can call staging ingestion. The integrated version should create a draft, show its status and wait for confirmation. Test a browser refresh, a second tab and a retry after an interrupted save.
2. **A genuine repeat meal.** Imagine two RM7.50 meals at the same stall on one date with no receipt number. The current fingerprint sees the same details. Show the matched record and retain the proposed entry. Test a reviewed exception with a confirmed purchase time or reference, plus a reason. If evidence is unavailable, keep it unresolved under the strict rule and count this as a usability failure to discuss.
3. **Fixing a mistake after saving.** If approved, edit the original transaction in an open term. Preview the old and new totals, recompute its duplicate identity while excluding itself, keep the original scan evidence and commit once. In the RM950 example, a RM28.50 purchase gives RM921.50. Correcting that same purchase to RM26.50 gives RM923.50. Test that the list still contains one purchase.

## How to test the recommendations

### Round 1 · Does the design make sense?

Recruit 6–8 IIUM students for a small formative round, seeking varied funding schedules, cash and QR habits, device access, language preferences and experience with budgeting tools. Include keyboard or assistive-technology users where feasible. Use fictional receipts and amounts, obtain consent and record anonymous task outcomes. This round identifies problems. It cannot estimate campus-wide prevalence.

1. Ask where the student most recently received proof of payment, when they recorded the expense and what device was nearby. Let them describe a real routine without sharing private records.
2. Compare the [v1 sketch](../05_user_experience/wireframes/README.md) with the proposed Home. Alternate ordering across participants and use comparable but different amounts. Ask “What does each figure mean?” and “What would change if the PTPTN payment arrives?” Avoid asking how much is safe to spend.
3. Start with a fictional receipt **on a phone**. Observe transfer to the laptop, camera denial and the choice of manual entry. Record transfer time, OCR time and correction time separately.
4. Ask for a RM7.50 manual lunch, then a second genuine meal at the same price. Follow with an accidental duplicate. Check both false blocks and duplicate debits.
5. Ask the participant to return after a simulated five-day absence, finish a draft, find one week's spending and enter a purchase dated during the break. Observe whether they know which week changed.
6. Ask how the shortfall wording felt, what seemed misleading, what they would want hidden in public and which task they would realistically repeat.

### Round 2 · Would they return?

After task failures are fixed, offer a voluntary two-week pilot with a small group and a midpoint check-in. Use participant-controlled logs or a short diary. Record whether participants had expenses to log, whether they returned without a prompt, what made them stop and whether they resumed. Separate prompted sessions from voluntary ones and identify days without purchases. Collect task counts and reasons without storing personal amounts or raw receipts in study notes.

| Proposed pilot check | How to interpret it |
| --- | --- |
| At least 7 of 8 explain the recorded balance and pending aid unaided | If fewer than eight attend, report raw counts. Revisit any confusion about pending money before the next round. |
| Median manual lunch entry under 20 seconds after one practice attempt | Time the form separately from launch. Compare narrow and wide sessions. Review errors before optimizing speed. |
| Every scripted repeat and retry results in one debit | Treat any second debit as a release blocker. Inspect distinct purchases wrongly blocked as a separate measure. |
| Every participant can recover from a missing amount or refused camera | Observe what required coaching. Test recovery again after revision. |
| Report who returned after a gap and why | Compare voluntary returns with opportunities to record purchases. Avoid claiming habitual use from a two-week pilot. |

These are proposed design targets. Student sessions and an integrated offline device test remain pending. Record observations using the [existing study template](user_research.md#how-to-record-a-session).

## Evidence and limits

This is a targeted design review of the five-feature brief, current design folder, local scanner and archived results, Malaysian institutional evidence, experimental and observational studies, and platform guidance. It is a narrative synthesis. The local studies describe specific samples, international studies provide hypotheses, and platform guidance informs interaction design. None establishes what every IIUM student wants. The proposed Home, copy, exception rules and pilot targets need direct validation before adoption.
