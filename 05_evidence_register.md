# Evidence Register

This register records the proof that each validation check was run, what the result was, and who approved it. Every entry points to a real GitHub Actions run so it can be traced back.

**Repository:** `<your repo link>`

**How to fill this in:** after each pipeline run, open the **Actions** tab, copy the run ID from the run URL (`.../actions/runs/<ID>`), copy the short commit hash, and record the result. Replace every `<...>` placeholder with real data. Do not invent run IDs or results.

---

## 1. Evidence Entries

| Pipeline run ID | Version / commit | Validation check | Result | Evidence / log reference | Approval status |
|---|---|---|---|---|---|
| `<run id 1>` | v1.0 / `<short sha>` | VC-01, VC-02, VC-03 | `<Pass>` | Actions artifact `vv-evidence-<run id 1>` | Approved |
| `<run id 2>` | v1.0 / `<short sha>` | VC-04 (deliberately failing test) | `<Fail>` | Actions run URL, screenshot `fail.png` | Rejected, fix required |
| `<run id 3>` | v1.1 / `<short sha>` | VC-04, VC-05 (after the fix) | `<Pass>` | Actions artifact `vv-evidence-<run id 3>` | Approved |
| `<run id 4>` | v1.1 / `<short sha>` | VC-06, VC-07, VC-08, VC-10 | `<Pass>` | Actions artifact `vv-evidence-<run id 4>` | Approved |

Each uploaded artifact contains `report.xml` (test report), `test-log.txt` (console log), and `evidence.txt` (run ID, commit, and date).

---

## 2. What Happens If a Build or Test Fails

1. The pipeline stops and the commit is marked as failed (red cross on GitHub).
2. The change cannot be merged into `main`, because branch protection requires passing status checks.
3. The failure is recorded in this register as "Rejected" and raised as a GitHub Issue describing the failing check.
4. The team finds the cause, fixes the code or the requirement, and pushes a new commit.
5. The pipeline runs again. Only a passing run is marked "Approved".
6. The system is not considered ready for release until every check in the validation checklist has a passing, approved entry here.

---

## 3. Release Readiness Summary

| Item | Status |
|---|---|
| All checklist items (VC-01 to VC-10) executed | `<Yes / No>` |
| All executed checks passed in the latest run | `<Yes / No>` |
| Failed runs documented with a fix | `<Yes / No>` |
| Evidence artifacts stored and linked | `<Yes / No>` |
| Decision | `<Ready for release / Not ready>` |
