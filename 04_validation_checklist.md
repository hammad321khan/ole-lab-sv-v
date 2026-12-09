# Task 3: Validation Checklist and CI Sequence

The checks below are written from the point of view of a staff member using the system. Each one is observable and testable.

**How to fill this in:** run the CI pipeline, then copy the real results into "Actual result" and "Status". Replace every `<...>` placeholder with real data from your GitHub Actions runs. Do not fill in results you have not seen.

---

## 1. Validation Checklist

| ID | Validation objective | Action / condition | Expected result | Actual result | Evidence ref | Status |
|---|---|---|---|---|---|---|
| VC-01 | Create a valid parcel request | Staff enters complete sender, recipient, and weight details | Request is created in REQUESTED state | `<fill in>` | `test_create_valid`, Run `<ID>` | `<Pass/Fail>` |
| VC-02 | Reject incomplete details | Submit a request with the recipient address missing | Request is rejected and an error message is shown | `<fill in>` | `test_incomplete_rejected`, Run `<ID>` | `<Pass/Fail>` |
| VC-03 | Accept a parcel | Accept a valid REQUESTED parcel | State changes to ACCEPTED | `<fill in>` | `test_accept`, Run `<ID>` | `<Pass/Fail>` |
| VC-04 | Block dispatch before acceptance | Try to dispatch a parcel that is still REQUESTED | Dispatch is refused and the state does not change | `<fill in>` | `test_dispatch_before_accept`, Run `<ID>` | `<Pass/Fail>` |
| VC-05 | Block duplicate active assignment | Assign the same parcel ID to a second dispatch request | Second assignment is refused | `<fill in>` | `test_duplicate_assignment`, Run `<ID>` | `<Pass/Fail>` |
| VC-06 | Handle a damaged parcel | Mark an accepted parcel as damaged, then try to dispatch it | State becomes EXCEPTION, exception is logged, dispatch is refused | `<fill in>` | `test_damaged_blocks_dispatch`, Run `<ID>` | `<Pass/Fail>` |
| VC-07 | Confirm dispatch | Dispatch a READY_FOR_DISPATCH parcel | State becomes DISPATCHED and a confirmation is shown | `<fill in>` | `test_full_dispatch`, Run `<ID>` | `<Pass/Fail>` |
| VC-08 | Handle an unavailable collection point | Set the collection point to CLOSED, then assign a parcel to it | Assignment is refused and an exception is recorded | `<fill in>` | `test_unavailable_point_blocks_assignment` or screenshot `<name>` | `<Pass/Fail>` |
| VC-09 | Restrict access to registered staff | Try to create a request without logging in | Access is denied | `<fill in>` | Manual check, screenshot `<name>` | `<Pass/Fail>` |
| VC-10 | Prevent changes after dispatch | Try to change the status of a DISPATCHED parcel | Change is refused | `<fill in>` | `test_no_change_after_dispatch`, Run `<ID>` | `<Pass/Fail>` |

**Note:** VC-08 and VC-10 need the extra tests listed in the repo. VC-09 is a manual check in this lab because the small state-machine model has no login screen. State this honestly in your report.

---

## 2. CI Validation Sequence

The pipeline runs automatically on every push and pull request using GitHub Actions (`.github/workflows/ci.yml`).

```
[1. Code Checkout] → [2. Build] → [3. Automated Tests] → [4. Report / Evidence Generation]
```

| Stage | Purpose |
|---|---|
| 1. Code checkout | Pulls the exact commit so every run tests a known, versioned copy of the code. |
| 2. Build | Sets up Python and installs dependencies to confirm the project builds without errors. |
| 3. Automated tests | Runs the pytest suite to check the behavior against the requirements and constraints. |
| 4. Report / evidence generation | Saves the test report, logs, run ID, and commit hash as downloadable proof. |

---

## 3. Traceability (Requirement → Check)

| Requirement | Validation check |
|---|---|
| REQ-01 | VC-09 |
| REQ-02 | VC-01, VC-02 |
| REQ-03 | VC-03 |
| REQ-04 | VC-04, VC-07, VC-10 |
| REQ-05 | VC-05 |
| REQ-06 | VC-06 |
| REQ-07 | VC-08 |
| REQ-08 | VC-07 |
