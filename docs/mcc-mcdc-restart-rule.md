# MCC and MC/DC – Restart Rule (BR-ENC-06)

**Area:** Task 2 – White-box unit testing
**Owner:** Ammn Khan (24I-3153)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document explains how Multiple Condition Coverage (MCC) and Modified Condition/Decision Coverage (MC/DC) were applied to the critical restart rule.

---

## 1. The Rule

**BR-ENC-06:** only a completed encounter can be restarted, and only within the allowed time window.

The decision has three conditions:

| Condition | Meaning |
|-----------|---------|
| **A** | The user is authorized |
| **B** | The encounter is completed |
| **C** | The encounter is still inside the time window |

Restart is allowed only when **A AND B AND C** are all true.

---

## 2. Multiple Condition Coverage (MCC)

MCC tests every combination of the three conditions: 2³ = **8 combinations**.

| A (authorized) | B (completed) | C (in window) | Restart allowed? |
|:---:|:---:|:---:|:---:|
| T | T | T | **Yes** |
| T | T | F | No |
| T | F | T | No |
| T | F | F | No |
| F | T | T | No |
| F | T | F | No |
| F | F | T | No |
| F | F | F | No |

---

## 3. MC/DC

MC/DC picks pairs of combinations where **only one condition changes and the outcome changes**. This proves each condition affects the decision on its own.

| Condition | Pair (A, B, C) | Outcome change |
|-----------|----------------|----------------|
| **A** | (T, T, T) vs (F, T, T) | Yes → No |
| **B** | (T, T, T) vs (T, F, T) | Yes → No |
| **C** | (T, T, T) vs (T, T, F) | Yes → No |

So 4 test cases are enough for MC/DC, compared with 8 for full MCC.

---

## 4. The Combination That Cannot Happen Normally

The combination **authorized, not completed, inside the window** (A = T, B = F, C = T) cannot be reached through the normal route, because the authorization check already rejects encounters that are not completed.

It is kept in the table to show this, and the view's own status check was tested in isolation (**API-ENC-010**).

---

## 5. Where to Find the Full Tables

Each row of the MCC table and each MC/DC pair is mapped to a real test ID in:

`testing/coverage/mcc-mcdc.md`

```powershell
Get-Content .\testing\coverage\mcc-mcdc.md
```
