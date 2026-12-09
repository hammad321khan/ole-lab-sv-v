# Verification Artifact Register

This register lists the controlled artifacts of the PDMS verification work. Every artifact is stored in the Git repository, and each version is marked with a Git tag so changes can be traced.

**Repository:** `<your repo link>`

| Artifact ID | Name | Version | Owner | Status | Change description |
|---|---|---|---|---|---|
| ART-01 | Requirements document (`docs/01_requirements.md`) | v1.1 | Hammad | Approved | v1.0: initial 8 requirements. v1.1: applied fixes for defects DEF-01 to DEF-05. |
| ART-02 | State model and specifications (`docs/03_state_model.md`) | v1.0 | Hammad | Approved | Added states, transitions, operation spec, constraints, and assertions. |
| ART-03 | Validation checklist (`docs/04_validation_checklist.md`) | v1.0 | Hammad | In Review | Added 10 user-level checks, each linked to a test or manual check. |
| ART-04 | Verification log / evidence register (`docs/05_evidence_register.md`) | v1.0 | Hammad | In Progress | Updated after every CI run with run ID, commit, and result. |
| ART-05 | CI pipeline (`.github/workflows/ci.yml`) | v1.0 | Hammad | Approved | Checkout, build, automated tests, and evidence upload stages. |
| ART-06 | Executable state model (`src/parcel.py`) and tests (`tests/test_parcel.py`) | v1.0 | Hammad | Approved | Code version of the state machine and the tests that check the constraints. |

## Version Tags Used

| Git tag | Meaning |
|---|---|
| `v1.0` | Baseline: first version of requirements and state model. |
| `v1.1` | Requirements corrected after the defect review. |

Commands used:

```bash
git tag -a v1.0 -m "Baseline requirements and state model"
git tag -a v1.1 -m "Requirements updated after defect review"
git push origin v1.0 v1.1
```

## Status Meanings

- **In Progress:** still being written or updated.
- **In Review:** complete, waiting for a check by another team member.
- **Approved:** reviewed and accepted as the controlled version.
