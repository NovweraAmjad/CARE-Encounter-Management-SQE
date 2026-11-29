# Access Control Testing – Summary

**Area:** Task 4 – Defensive security
**Owner:** Ammn Khan (24I-3153)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document summarises the role-based access testing of the encounter workflows. All testing used synthetic data and CARE's local test accounts only. No destructive or active attack testing was done, and no real credentials or patient data appear in any report.

---

## 1. Approach

An access matrix was built for the two roles, and every cell was turned into an automated Playwright check that calls the real API. For AC-09 and AC-10, the check also opens the real page.

| Role | Account |
|------|---------|
| Doctor | `care-doctor` |
| Volunteer | `care-volunteer` |

**Test location:** `testing/security/`

---

## 2. Access Matrix and Results

| Check | Who | Action | Expected | Seen in final recorded run |
|-------|-----|--------|----------|----------------------------|
| AC-01 | Doctor | Read encounter | Allowed | Allowed (200) |
| AC-02 | Volunteer | Read same encounter | Denied | Denied (403) |
| AC-03 | Doctor | List facility encounters | Allowed | Allowed (200) |
| AC-04 | Volunteer | List facility encounters | Denied | Empty list (count 0) |
| AC-05 | Volunteer | Create encounter | Denied | Denied (403) |
| AC-06 | Volunteer | Update / cancel encounter | Denied | Denied (403), record unchanged |
| AC-07 | Doctor | Update open encounter | Allowed | Allowed (200) |
| AC-08 | No login | Read encounter | Denied | Denied (403) |
| AC-09 | Doctor | Open encounter page | Allowed | Page shown |
| AC-10 | Volunteer | Open encounter page | Denied | Page not shown, permission message |
| SC-01 | Doctor | Session storage review | Documented | Tokens stored in localStorage (finding F-01) |
| SC-02 | Doctor | Logout revokes tokens | Revoked | Old token rejected after logout |

---

## 3. The AC-05 Investigation (Finding F-07)

In the screenshot run, **AC-05 returned 400 instead of 403** (11 passed, 1 failed).

**Cause:** earlier browser runs had left the test patient with 5 open encounters. When the volunteer tried to create an encounter, CARE checked the active-encounter limit **before** checking permission, and answered 400 "Patient already has maximum number of active encounters (5)". The same request repeated by hand gave the same 400.

| Aspect | Assessment |
|--------|------------|
| **Was access blocked?** | Yes. The volunteer was blocked and nothing was saved. No denied role received a 2xx response, so the security exit criterion still holds. |
| **What is the problem?** | A user with no access to the patient can learn that the patient is at the encounter limit, a small information leak. |
| **Root cause** | In the create endpoint, `validate_data` runs before `authorize_create` |
| **Logged as** | **F-07 (Low)**, linked to risk PR-08 |
| **Fix** | Check permission first, then validate |

When the patient is below the limit (as in the recorded run and in CI), AC-05 returns 403 and passes.

---

## 4. How to Run

Prerequisites: CARE backend and frontend running locally with fixtures loaded.

```powershell
cd testing\security
$env:E2E_BASE_URL = "http://127.0.0.1:4000"
npx playwright test --config=playwright.security.config.ts
```

---

## 5. Related Files

| What | Where |
|------|-------|
| Security tests and config | `testing/security/` |
| Full security report | `testing/security/SECTION4-REPORT.md` |
