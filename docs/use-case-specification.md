# Use Case Specification – CARE Encounter Management

**Area:** Task 2 – Browser testing (Playwright)
**Owner:** Meerab Riaz (24I-3173)
**Course:** SE3002 Software Quality Engineering, FAST NUCES Islamabad

This document specifies the two use cases that the automated Playwright browser tests are based on. Each use case has one main flow, two alternative flows and two exception flows, with pre- and postconditions and traceability to the requirements and business rules.

---

## UC1 – Create Patient Encounter (Workflow 1)

| Part | Description |
|------|-------------|
| **Actor** | Doctor (`care-doctor`) |
| **Goal** | Record a new encounter for a patient in the facility |
| **Preconditions** | Doctor is logged in; patient and facility exist; patient has fewer than 5 active encounters in the facility; doctor belongs to a department of the facility |
| **Trigger** | Doctor clicks **Create Encounter** on the patient's Encounters tab |

### Main flow

1. Doctor opens the patient record.
2. Doctor clicks **Create Encounter**.
3. Doctor selects encounter type, status, priority, department and start date.
4. Doctor submits the form.
5. System saves the encounter and links it to the patient and facility.
6. System shows a success message and opens the new encounter page.

### Alternative flows

| ID | Condition | System behaviour | Rule |
|----|-----------|------------------|------|
| ALT-1 | Status is **planned** and the start date is in the future | Encounter is accepted | BR-ENC-02 |
| ALT-2 | Type is **Emergency** with **urgent** priority | Encounter is created with those values | — |

### Exception flows

| ID | Condition | System behaviour | Rule |
|----|-----------|------------------|------|
| EXC-1 | Form submitted without an encounter type | Submission blocked; "Required" shown; no request sent | — |
| EXC-2 | Patient already has 5 active encounters | Server rejects the request with the limit message | BR-ENC-01 |

### Postconditions

- **Success:** one new encounter exists, linked to the patient and facility, with exactly one status-history entry.
- **Failure:** no record is created.

---

## UC2 – Complete Patient Encounter (Workflow 2)

| Part | Description |
|------|-------------|
| **Actors** | Doctor (`care-doctor`); Volunteer (`care-volunteer`) for the exception flow |
| **Goal** | Close an open encounter |
| **Preconditions** | An open encounter exists (created by UC1); the user is allowed to update it |
| **Trigger** | User opens the encounter and selects **Actions → Mark as Completed** |

### Main flow

1. Doctor opens the encounter.
2. Doctor opens **Actions** and clicks **Mark as Completed**.
3. System asks for confirmation.
4. Doctor confirms.
5. System sets status to completed, sets the end time and adds a status-history entry.
6. System shows "Encounter Completed".

### Alternative flows

| ID | Condition | System behaviour | Rule |
|----|-----------|------------------|------|
| ALT-1 | Encounter is **inpatient** and the patient is **not discharged** | User is routed to the discharge questionnaire instead of completing directly | BR-ENC-04 |
| ALT-2 | Encounter already has an end time | The existing end time is kept | BR-ENC-05 |

### Exception flows

| ID | Condition | System behaviour | Rule |
|----|-----------|------------------|------|
| EXC-1 | User cancels the confirmation | Encounter stays open; nothing changes | — |
| EXC-2 | Volunteer (no permission) opens the encounter | Page is not shown; update is denied (403) | FR-ENC-09 |

### Postconditions

- **Success:** status is completed, end time is set, start time is unchanged, one status-history entry is added.
- **Failure:** the encounter is unchanged.

---

## Traceability

| Use case flow | Requirements | Business rules |
|---------------|--------------|----------------|
| UC1 Main | FR-ENC-01, FR-ENC-04 | BR-ENC-03 |
| UC1 ALT-1 | FR-ENC-03 | BR-ENC-02 |
| UC1 ALT-2 | FR-ENC-03 | — |
| UC1 EXC-1 | FR-ENC-03 | — |
| UC1 EXC-2 | FR-ENC-02 | BR-ENC-01 |
| UC2 Main | FR-ENC-05, FR-ENC-06, FR-ENC-08 | BR-ENC-03, BR-ENC-05 |
| UC2 ALT-1 | FR-ENC-07 | BR-ENC-04 |
| UC2 ALT-2 | FR-ENC-08 | BR-ENC-05 |
| UC2 EXC-1 | FR-ENC-06 | — |
| UC2 EXC-2 | FR-ENC-09 | — |

---

## How the flows are verified

Each of the 10 flows is an automated Playwright test in Chromium (`testing/e2e/specs/`). Every test checks its postconditions in two places:

- **On screen:** success or error message, status badge, URL
- **Through the API:** the stored encounter record

Result: 10/10 flows passing, and 30/30 across three consecutive runs.
