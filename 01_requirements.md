# Task 1: Requirement Analysis – Parcel Dispatch Management System (PDMS)

**Course:** Software Verification and Validation – Open Ended Lab
**Student:** Hammad | **Roll No:** `<your roll number>`
**Repository:** `<your repo link>`

---

## 1. Introduction

This report covers the verification and validation (V&V) work for the Parcel Dispatch Management System (PDMS). The system helps registered courier staff create parcel requests, accept them, assign them to a collection point, and confirm dispatch.

As the V&V team, our job was to check that the requirements are clear and testable, model how the system should behave, and collect proof that it works before it is released. This file contains the requirement set, the defect log, and the glossary.

---

## 2. System Requirements

Each requirement describes one specific behavior of the system.

| ID | Requirement |
|---|---|
| REQ-01 | The system shall allow only logged-in, registered staff to create a parcel dispatch request. |
| REQ-02 | The system shall reject a parcel request unless sender name, sender address, recipient name, recipient address, and parcel weight are all provided and valid. |
| REQ-03 | The system shall change a parcel's status from REQUESTED to ACCEPTED only after all request details pass validation. |
| REQ-04 | The system shall not dispatch a parcel unless its status is READY_FOR_DISPATCH. |
| REQ-05 | The system shall not assign a parcel to a second dispatch request while it already has an active dispatch assignment. |
| REQ-06 | When a parcel is marked damaged, the system shall record an exception with a timestamp and block dispatch of that parcel. |
| REQ-07 | When a collection point becomes unavailable, the system shall record an exception and block assignment or dispatch to that collection point. |
| REQ-08 | After a successful dispatch, the system shall generate a dispatch confirmation containing the parcel ID, collection point, and dispatch time. |

---

## 3. Requirement Defect Log

After reviewing the requirements above, we found the following problems.

| Defect ID | Req ID | Description | Category | Severity | Suggested correction |
|---|---|---|---|---|---|
| DEF-01 | REQ-02 | The word "valid" is not defined. It is unclear what counts as a valid address or weight, so a tester cannot decide pass or fail. | Ambiguity | High | Define the rules, e.g. "weight must be between 0.1 kg and 50 kg; addresses must be non-empty and at most 200 characters." |
| DEF-02 | REQ-06 | The requirement says damaged parcels are blocked, but it does not say who can mark a parcel damaged or at which stages this is allowed. | Incompleteness | Medium | Add: "Authorised staff may mark a parcel damaged while it is in REQUESTED, ACCEPTED, or READY_FOR_DISPATCH." |
| DEF-03 | REQ-07 | "Becomes unavailable" has no measurable trigger. The system cannot react unless it knows what makes a point unavailable. | Unverifiability | High | Define: "A collection point is unavailable when its status is set to CLOSED or FULL by an administrator." |
| DEF-04 | REQ-03 / REQ-04 | REQ-03 ends at ACCEPTED, but REQ-04 needs READY_FOR_DISPATCH. The step between them (assigning a collection point) is not covered by any requirement. | Inconsistency / Incompleteness | Medium | Add a requirement: "The system shall move a parcel from ACCEPTED to READY_FOR_DISPATCH when an available collection point is assigned." |
| DEF-05 | REQ-08 | "Confirmation" does not say how it is delivered (screen, email, PDF), so it is hard to verify. | Ambiguity | Low | State: "The confirmation shall be shown on screen and stored in the parcel record." |

**Note:** After this review, the requirements were updated to version v1.1 with the corrections above (see the artifact register).

---

## 4. Glossary

| Term | Meaning |
|---|---|
| Parcel Request | A record created by staff containing sender, recipient, and parcel details. |
| Registered Staff | A user with a valid account who is allowed to create and update parcel requests. |
| Accepted | The request passed validation and is approved for further processing. |
| Ready for Dispatch | The parcel is accepted and has been assigned to an available collection point. |
| Dispatched | The parcel has left the collection point and a dispatch confirmation has been issued. |
| Damaged | The parcel is physically damaged and has been flagged in the system. A damaged parcel cannot be dispatched. |
| Unavailable | A collection point whose status is CLOSED or FULL. Parcels cannot be assigned to it. |
| Active Dispatch Assignment | A link between a parcel and a collection point that has not yet been completed or cancelled. |
| Exception | A recorded event showing that the parcel hit an invalid or blocked condition. |
