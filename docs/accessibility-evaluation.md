# Usability and Accessibility Evaluation – CARE Encounter Management

**Area:** Task 3 – Usability and accessibility
**Owner:** Meerab Riaz (24I-3173)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document summarises the usability and accessibility evaluation of the two encounter workflows: the method, the findings in priority order, the fix that was made and how it was verified.

---

## 1. Method

| Item | Detail |
|------|--------|
| **Tools** | Google Lighthouse (accessibility score out of 100) and axe-core (rule violations with impact levels) |
| **Workflow 1 screen** | The Create Encounter dialog, audited while open |
| **Workflow 2 screen** | The encounter page with the Actions panel open |
| **Counting rule** | An issue reported by both tools is counted once |
| **Manual check** | Keyboard-only completion of the create workflow |

---

## 2. Findings in Priority Order

| # | Issue | Impact on users | Priority | Status |
|---|-------|-----------------|----------|--------|
| A1 | Time input in the Create dialog has no accessible name; the future-date error is not linked to the field (axe `label`, critical) | A screen-reader user hears an unnamed box and never hears why the form was rejected | 1 – fix now | **Fixed** (DEF-04) |
| A4 | Empty, unnamed button on the encounter page (`aria-command-name`, serious) | Keyboard users land on a control that announces nothing | 2 | Open (DEF-06) |
| U2 | After Submit, Tab moves focus outside the dialog | Keyboard users lose their place | 2 | Open (DEF-09) |
| A2 | Calendar icon is an image without a name (`svg-img-alt`, serious) | An extra unnamed "image" is announced | 3 | Open (DEF-05) |
| A5 | Quick-action names differ from their visible text (e.g. "Symptoms" vs "Add Symptom") | Voice-control users cannot say what they see | 3 | Open (DEF-07) |
| A3 | `aria-label` on a plain div for the status dot | Status is not read out | 4 | Open (DEF-08) |
| A6 | A billing request returns 400 on every page load | Wasted request; noise for support | 4 | Open (DEF-12) |
| U3 | Missing encounter type only says "Required" | User is not told which field to fix | 4 | Open (DEF-10) |

---

## 3. The Fix (A1)

**Why A1 was chosen:** it is the only critical-impact issue, and it sits on the main create workflow. A screen-reader user could not tell which field failed or why.

**What changed:** a one-component change to `CreateEncounterForm.tsx`. The time input is wrapped in the form control, so it receives the label **"Date and Time"** and the business-rule error is announced together with the field.

**How it is stored:** as a small patch that CI applies to the CARE baseline, so the upstream code itself is not modified:

`testing/accessibility/after/care_fe-create-encounter-fix.patch`

---

## 4. Verification – Before and After

Both tools were re-run on the same Create Encounter dialog after applying the patch.

| Measure | Before | After |
|---------|--------|-------|
| Lighthouse accessibility score | 94 | 99 |
| axe-core violations | 2 rules (`label`, `svg-img-alt`) | 1 rule (`svg-img-alt`) |
| Time input accessible name | none | "Date and Time" |
| Business-rule error linked to the field | no | yes |
| Unique issues overall | 6 | 5 |

Full comparison: `testing/accessibility/comparison.md`

---

## 5. Keyboard-Only Test (E2E-ENC-001)

The main create test is completed using only the keyboard. It:

1. Records the focus order: **Date → Time → Type → Status → Priority → Department → Create**
2. Enters a value the rule rejects (tomorrow + In Progress)
3. Checks that the error appears directly under the Date field and that no request was sent
4. Corrects the value with the keyboard and submits successfully

The recorded focus order is attached to the Playwright report as `keyboard-focus-order.json`.

---

## 6. Remaining Work

The fix for A1 is verified. The remaining seven issues are logged as open defects. The two priority-2 issues should be addressed next:

- **A4 (DEF-06):** give the empty button an accessible name
- **U2 (DEF-09):** keep focus inside the dialog after Submit
