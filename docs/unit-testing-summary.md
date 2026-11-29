# White-Box Unit Testing – Summary

**Area:** Task 2 – White-box unit testing
**Owner:** Ammn Khan (24I-3153)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document summarises the white-box unit testing of the CARE encounter business rules: how the tests run, the coverage achieved and why some file-level code is left uncovered.

---

## 1. Approach

| Item | Detail |
|------|--------|
| **Test level** | Unit tests that call the business-rule functions directly |
| **Runner** | Django's test runner, inside the CARE backend container |
| **Coverage tool** | coverage.py |
| **Coverage gate** | A script that fails if any selected business-rule function is below 100% statement or branch coverage |
| **Test location** | `testing/unit/` |

---

## 2. Results

| Measure | Result |
|---------|--------|
| Backend tests (unit, API/integration, generator) | **74 tests, all passing** ("Ran 74 tests … OK") |
| Stability | Passing on 3 consecutive runs |
| Statement coverage of business-rule functions | **100%** |
| Branch coverage of business-rule functions | **100%** |
| Coverage gate | **PASS** |

---

## 3. Why Whole Files Are Not at 100%

The rule functions are fully covered, but the files that contain them are lower:

| File | File-level coverage |
|------|---------------------|
| `encounter.py` | 68% |
| authorization module | 59% |

The uncovered lines belong to features **outside the two workflows** under test, such as organization management, care-team actions, identifier management, and permission helpers for medication and reports. Testing them would not reduce any risk in the risk register, so the justification is recorded per rule in:

`testing/coverage/business-rule-audit.md`

---

## 4. How to Run

**Run all backend tests (PowerShell):**

```powershell
docker cp testing/. care-backend-1:/tmp/care_testing/
docker exec care-backend-1 bash -lc 'cd /app && PYTHONPATH=/tmp:/app DJANGO_SETTINGS_MODULE=config.settings.test /.venv/bin/python manage.py test care_testing.unit care_testing.integration care_testing.generators --keepdb -v 2'
```

**Run the coverage gate:**

```powershell
python testing/mutation/coverage_quality_gate.py
```

**View the per-rule coverage audit:**

```powershell
Get-Content .\testing\coverage\business-rule-audit.md
```

**View the test-case register:**

```powershell
Import-Csv .\testing\evidence\test-case-register.csv | Format-Table -AutoSize
```

---

## 5. Related Files

| What | Where |
|------|-------|
| Unit tests | `testing/unit/` |
| Coverage configuration | `testing/coverage/.coveragerc` |
| Coverage report | `testing/coverage/coverage-report.txt` |
| Per-rule audit | `testing/coverage/business-rule-audit.md` |
| MCC / MC/DC tables | `testing/coverage/mcc-mcdc.md` |
| Test-case register | `testing/evidence/test-case-register.csv` |
