# Automated Test Data Generation – Summary

**Area:** Task 2 – API testing and data generation
**Owner:** Ammn Khan (24I-3153)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document explains how test data for the encounter API is generated automatically from an OpenAPI specification, and how the generator was proven to adapt when the specification changes.

---

## 1. How It Works

| Step | What happens |
|------|--------------|
| 1 | An OpenAPI specification describes the encounter endpoints and their limits |
| 2 | The generator reads the limits directly from that specification |
| 3 | It produces the equivalence classes and three-point BVA values automatically |
| 4 | Generated cases are saved as JSON files and run against the real API |

Because the limits come from the spec, nobody has to hand-type test data, and the data stays correct if a limit changes.

| Component | Location |
|-----------|----------|
| OpenAPI specification | `testing/openapi/encounter-openapi.yaml` |
| Generator | `testing/generators/encounter_data_generator.py` |
| Generator tests | `testing/generators/test_encounter_generator.py` |

---

## 2. Proof: Regeneration After Two Constraint Changes

To prove the generator really reads the spec, two constraints were changed in a second version of the specification (v2) and the data was regenerated. The generator picked up both changes **with no code change**.

| Constraint | Original spec (v1) | Changed spec (v2) | Regenerated BVA values |
|------------|--------------------|-------------------|------------------------|
| Active encounter limit | 5 | 3 | 2 / 3 / 4 (was 4 / 5 / 6) |
| `external_identifier` max length | 100 | 12 | 11 / 12 / 13 (was 99 / 100 / 101) |

Evidence: `testing/evidence/two-constraint-regeneration.json`

---

## 3. Results

| Measure | Result |
|---------|--------|
| Generator tests | **5 of 5 passing**, including regeneration for the v2 spec |
| Generated valid classes run against the real API | **28**, all executed by **API-ENC-045** |

---

## 4. Generated Data Files

| File | Contents |
|------|----------|
| `test-data/generated-cases-v1.json` | Cases generated from the original specification |
| `test-data/generated-cases-v2.json` | Cases generated from the changed specification |

---

## 5. How to Run

```powershell
docker exec care-backend-1 bash -lc 'cd /app && PYTHONPATH=/tmp:/app DJANGO_SETTINGS_MODULE=config.settings.test /.venv/bin/python manage.py test care_testing.generators -v 2'
cat testing/evidence/two-constraint-regeneration.json
```
