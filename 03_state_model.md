# Task 2: Formal Modeling and Behavioral Verification

This file models how a parcel moves through the PDMS and states the rules the system must always follow.

---

## 1. System States

| State | Meaning |
|---|---|
| REQUESTED | Parcel request created but not yet validated. |
| ACCEPTED | Details validated and the request is approved. |
| READY_FOR_DISPATCH | Parcel is assigned to an available collection point. |
| DISPATCHED | Parcel has been sent and a confirmation issued (final state). |
| EXCEPTION | A problem was recorded (damaged parcel, unavailable collection point, or invalid details). Dispatch is blocked. |

---

## 2. State Diagram

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> ACCEPTED: details valid
    REQUESTED --> EXCEPTION: invalid details
    ACCEPTED --> READY_FOR_DISPATCH: collection point assigned
    ACCEPTED --> EXCEPTION: parcel damaged
    READY_FOR_DISPATCH --> DISPATCHED: dispatch confirmed
    READY_FOR_DISPATCH --> EXCEPTION: point unavailable or damaged
    DISPATCHED --> [*]
```

---

## 3. State-Transition Table

| Current state | Event / condition | Next state | Action |
|---|---|---|---|
| REQUESTED | accept, details complete and valid | ACCEPTED | Save status, log acceptance |
| REQUESTED | invalid_details | EXCEPTION | Record exception, notify staff |
| ACCEPTED | assign, point available and no active assignment | READY_FOR_DISPATCH | Create active assignment |
| ACCEPTED | damaged | EXCEPTION | Record damage, block dispatch |
| READY_FOR_DISPATCH | dispatch, parcel not damaged | DISPATCHED | Issue confirmation, close assignment |
| READY_FOR_DISPATCH | point_unavailable or damaged | EXCEPTION | Record exception, release assignment |

EXCEPTION is a holding state. To continue, staff must create a corrected request.

---

## 4. Valid Transitions

1. **REQUESTED → ACCEPTED** (details valid). This is the normal first step after validation.
2. **ACCEPTED → READY_FOR_DISPATCH** (collection point assigned). A parcel is only ready once it has a destination point.
3. **READY_FOR_DISPATCH → DISPATCHED** (dispatch confirmed). This is the normal completion of the process.
4. **READY_FOR_DISPATCH → EXCEPTION** (point unavailable). The problem is recorded instead of being ignored.

---

## 5. Invalid Transitions

| Invalid transition | Why it must not be allowed |
|---|---|
| REQUESTED → DISPATCHED | It skips acceptance and validation, so an unchecked parcel could be sent out. This violates REQ-04. |
| ACCEPTED → DISPATCHED | It skips collection point assignment, so nobody would know where the parcel goes. |
| EXCEPTION → DISPATCHED | A damaged parcel or an unavailable point would be ignored. This violates REQ-06 and REQ-07. |
| DISPATCHED → ACCEPTED | A parcel that has already left cannot go back. It would break the history and allow double dispatch. |
| READY_FOR_DISPATCH → READY_FOR_DISPATCH (second assignment) | It would create two active assignments for one parcel, violating REQ-05. |

---

## 6. Operation Specification: `DispatchParcel`

| Item | Specification |
|---|---|
| Inputs | `parcelId`, `staffId`, `dispatchTime` |
| Preconditions | 1. `staffId` belongs to registered staff. 2. `state(parcelId) = READY_FOR_DISPATCH`. 3. `damaged(parcelId) = false`. 4. The assigned collection point is available. 5. Exactly one active assignment exists for the parcel. |
| Postconditions | 1. `state(parcelId) = DISPATCHED`. 2. A confirmation record exists with parcel ID, collection point, and time. 3. The active assignment is closed. |
| On failure | The state stays unchanged, an exception is recorded, and no confirmation is created. |

**Hoare-style notation:**

```
{ state(p) = READY_FOR_DISPATCH ∧ ¬damaged(p) ∧ available(cp(p)) ∧ |active(p)| = 1 }
                          DispatchParcel(p)
{ state(p) = DISPATCHED ∧ confirmed(p) ∧ |active(p)| = 0 }
```

---

## 7. System Constraints

| ID | Constraint (plain English) | Predicate |
|---|---|---|
| C1 | A parcel must be accepted before it is dispatched. | ∀p: dispatched(p) ⇒ wasAccepted(p) |
| C2 | A parcel cannot have more than one active assignment. | ∀p: \|activeAssignments(p)\| ≤ 1 |
| C3 | A damaged parcel cannot be dispatched. | ∀p: damaged(p) ⇒ ¬dispatched(p) |
| C4 | A parcel cannot be assigned to an unavailable collection point. | ∀p, c: assigned(p, c) ⇒ available(c) |

---

## 8. Assertions

**A1:** No parcel reaches DISPATCHED without passing through ACCEPTED and READY_FOR_DISPATCH.

```
∀p: state(p) = DISPATCHED ⇒ history(p) contains ACCEPTED ∧ READY_FOR_DISPATCH
```

**A2:** A parcel in EXCEPTION can never become DISPATCHED.

```
∀p: state(p) = EXCEPTION ⇒ □ ¬(state(p) = DISPATCHED)
```

(□ means "always, from now on".)

### Counterexample Trace (violating A1)

```
Step 1: createRequest(P9)   → state = REQUESTED
Step 2: dispatch(P9)        → state = DISPATCHED   ✗ (acceptance and assignment skipped)
```

**What the counterexample reveals:** the system allowed a status change without checking the current state. This shows that a guard condition is missing in `dispatch()`. The fix is to add a precondition so dispatch only works from READY_FOR_DISPATCH. This is exactly what the automated test `test_dispatch_before_accept` checks in the CI pipeline.

---

## 9. Consistency Check

| Constraint / assertion | Enforced by transition rule | Checked by test |
|---|---|---|
| C1, A1 | Only READY_FOR_DISPATCH → DISPATCHED is allowed | `test_dispatch_before_accept`, `test_full_dispatch` |
| C2 | Assign is refused if an active assignment exists | `test_duplicate_assignment` |
| C3, A2 | Damaged parcels move to EXCEPTION and cannot proceed | `test_damaged_blocks_dispatch` |
| C4 | Assign is refused for an unavailable point | `test_unavailable_point_blocks_assignment` |
