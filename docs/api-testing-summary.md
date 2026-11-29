# API and Integration Testing – Summary

**Area:** Task 2 – API testing and data generation
**Owner:** Ammn Khan (24I-3153)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document summarises the API and integration testing of the CARE encounter endpoints: the techniques used, the coverage criteria met, and the defects the tests found.

---

## 1. Approach

API tests send real HTTP requests to CARE's REST endpoints through Django's test client, then read the database back to check what was actually stored.

| Technique | How it was applied |
|-----------|--------------------|
| **Equivalence partitioning (EP)** | Every input split into valid and invalid classes |
| **Boundary value analysis (BVA)** | Three-point BVA: just below, on and just above each limit |
| **Cross-workflow testing** | Create with Workflow 1, then complete with Workflow 2 on the same record |

**Test location:** `testing/integration/`

---

## 2. Equivalence Classes and Boundaries

| Input | Valid classes | Invalid classes | 3-point BVA |
|-------|---------------|-----------------|-------------|
| Active encounters (BR-ENC-01) | 0–4 active; terminal statuses not counted | 5 or more active | 4 active → 5th created; 5 active → 6th rejected (400); 6 active never stored |
| `external_identifier` length | Up to 100 characters | Over 100 | 99 → 200, 100 → 200, 101 → 500 (DEF-01) |
| `status` | planned, in_progress, on_hold, … | Unknown value | Every enum value tested |
| `encounter_class` / `priority` | Each enum value | Unknown value | Every enum value tested |
| `period` (start / end) | End after start, timezone-aware | End before start, naive dates | start = end; end one second earlier |
| `patient` / `facility` | Existing UUID | Random or malformed UUID | — |
| Restart age (BR-ENC-06) | Inside the window | Outside the window | limit − 1 s, at limit, limit + 1 s |

---

## 3. API Coverage Criteria Met

- Every endpoint the workflows use is called: **create, list, retrieve, update, restart**
- Every documented status code is produced at least once: **200, 400, 403, 404**
- Every parameter is tested with valid and invalid values
- Every response field the workflows depend on is read back and checked

---

## 4. Cross-Workflow Checks

The tests create an encounter through Workflow 1 and then complete it through Workflow 2, checking that the same record:

- moves from **in progress** to **completed**
- gains an **end time**
- gets **exactly one** new status-history entry

**API-ENC-043** walks through all **40 allowed status changes** and reads the status history back after each one.

---

## 5. Defects Found by the API Tests

| Defect | Input | Actual result | Expected result |
|--------|-------|---------------|-----------------|
| **DEF-01** | 101-character `external_identifier` | HTTP 500 (server crash) | HTTP 400 |
| **DEF-02** | `hospitalization: null` | HTTP 500 (server crash) | HTTP 400 |
| **DEF-03** | In-progress encounter with a future start date | Accepted by the API | Rejected (the browser form blocks it) |

DEF-03 matters because the future-start rule (BR-ENC-02) is enforced only in the frontend form, so any API client can bypass it.

---

## 6. How to Run

```powershell
docker cp testing/. care-backend-1:/tmp/care_testing/
docker exec care-backend-1 bash -lc 'cd /app && PYTHONPATH=/tmp:/app DJANGO_SETTINGS_MODULE=config.settings.test /.venv/bin/python manage.py test care_testing.integration --keepdb -v 2'
```

---

## 7. Related Files

| What | Where |
|------|-------|
| API / integration tests | `testing/integration/` |
| OpenAPI specification | `testing/openapi/encounter-openapi.yaml` |
| Defect register | `docs/defects/defect-register.md` |
| Business rules | `docs/business-rules.md` |
