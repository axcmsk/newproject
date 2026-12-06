# Workflow refresh preliminary review

## Inputs and boundary

- Role: independent REVIEWER, static only; requested `gpt-6-astra/high`.
- Brief: [185-workflow-refresh](185-workflow-refresh.md), SHA-256
  `d1593118ba602e6b85f93474ee043eda43d5c380bf8ae28cc46a1de941be4a93`.
- Baseline/review-start HEAD: `83c927f2686fbf69b1600ae06b8b19cc098969ac`.
- Frozen working-tree identity: `/tmp/newproject-workflow-refresh-snapshot.json`,
  SHA-256 `de6794f2ea53c28e409178b80d58078efc30098cda9550aa75809dfcd09d29d2`.
  All 36 manifest file hashes match; HEAD remains at the baseline.
- Source requirements: brief plus the named AGENTS, PROCESS, RUNTIME, LIMITS and
  MERGE files at DiBBS `2fe4e012f47ea737683d94b3b87784772a9c3b8a`.
- Scope: substantive 21-file tracked diff, brief, merge tests and saved evidence;
  focused root/base alignment and changed heavy-rule interactions. Root is normal.
- Excluded: final committed-input acceptance, report commit, integration and
  HUMAN's separate post-commit whole-text audit.
- Assigned write: `docs/worklog/186-workflow-refresh-review.md` only.

## Verdict

**BLOCKED** for final acceptance: mandatory committed inputs are unavailable.
Substantive preliminary disposition: **CHANGES_REQUESTED** for F1. No conditional
acceptance or delegated closure; affected review returns to REVIEWER.

### F1 — Restore retention records for disposable resources

Location: `template/heavy/docs/workflow/HEAVY.md`, Resources and storage,
lines 217–231 in the reviewed snapshot.

The baseline required retained resources to have a reason, owner and release
condition. The replacement names these fields only for retained raw data/minimum
files. Retained containers, volumes and other disposable fixtures are merely
retained/reported when changed or unverified. Creation-time identity, owner and
purpose do not supply a continuing retention reason or release condition.

This loses an existing safeguard required by brief item 6. DiBBS RUNTIME,
Disposable fixture closeout and storage, item 6, also explicitly covers every
retained disposable resource. Fixtures could otherwise remain without a recorded
release condition despite bounded cleanup.

Closure: explicitly require every retained disposable resource's exact identity,
retention reason, owner and expiry or release condition in existing task evidence
or STATE. Preserve narrower raw-data rules and active/uncertain-resource
protection. Supply affected checks and corrected source identity for independent
review. LEAD has acknowledged F1 and owns the correction.

### B1 — Committed review and closeout are unavailable

Location: brief Access limitation; PROJECT-RULES Checks, review and commit;
PROCESS Direct implementation by LEAD and Stage closeout.

LEAD reports Git ref creation denied with `Operation not permitted`, with no
available access request. The source and report are uncommitted. A frozen
working-tree identity supports this preliminary inspection but cannot satisfy
the mandatory committed-input gate. REVIEWER attempted no Git writes or bypass.

Closure: after legitimate Git access is available, LEAD supplies checked,
committed inputs and their relationship to this snapshot. REVIEWER completes
committed-input review and its report commit; independent acceptance precedes
closeout. The separate whole-text audit remains pending after the requested
commit/review sequence. F1 resolution alone cannot close B1.

## Static assessment and evidence

No other material defect was found in the assigned diff. Common changes preserve
dependencies, approvals, independent review and report-prefix ownership while
adding concise communication, autonomous dispatcher progression, automated-test
defaults and commit preparation. Designated targets default to main and must be
recorded; integration stays in the same stage/budget, respecting stops and branch
retention without push/deployment/deletion authority. Root/base common content
matches except the established root PROJECT-RULES introduction. Changed relative
links and closeout anchors resolve in root/base and composed heavy layouts.

Heavy readiness covers full execution/remaining paths and prerequisite failures,
with ordinary lint/small-test exemptions. Storage retains authorization and
active/uncertain-resource safeguards, subject to F1, plus backup/cache separation.
Non-stop continuation preserves unknown-allowance stops, reserves, review,
approvals, numeric limits and attempt counts. No DiBBS runtime authority was imported.

The helper only adds argparse's target option and passes it into the existing
validated path. Exact local refs, checked-out target, cleanliness, merge modes,
source preservation, hooks and partial-failure handling remain intact. New
real-Git tests cover both modes, parents/content, source/unrelated-main
preservation, option positioning and specific refusal reasons with preserved
state. Existing tests retain default-main and failure-path coverage. No new
readability or compatibility defect was found.

Saved evidence inspected, not rerun by REVIEWER:

- `/tmp/newproject-workflow-refresh-check.log`: Ruff formatting/lint pass;
  77 tests pass in 30.453 seconds, including both new target tests.
- `/tmp/newproject-workflow-refresh-coverage.log`: 77 tests pass in 51.424 seconds;
  JSON/HTML reports generated.
- Manifest-matched `coverage.json`: merge helper 86/88 covered statements; missing
  lines 61 and 101 are existing concurrent-tip/topology guards, inspected with
  code/tests. New target argument path covered. No percentage threshold inferred.
- Brief records successful `git diff --check`, common-file comparison and link
  inspection; these reported checks are distinct from this static review.

No optional wording correction is required. No executable project checks, CI or
Git mutations were performed. Only source/evidence reading and report writing
occurred. This focused review does not replace the requested whole-text audit.

## Handoff

Report writer ownership released. LEAD owns F1 correction, affected checks and
updated handoff. REVIEWER must inspect the correction. B1 blocks final acceptance
and closeout; the report remains uncommitted under the known restriction.

## Affected review, round 2

Reviewed `/tmp/newproject-workflow-refresh-snapshot-r2.json`, SHA-256
`b32695b5a9dd26358eaf731fc10ff50377cf3d9131e8462c6e1374d0f2e2f48f`.
All 36 hashes match; only HEAVY and brief185 changed from the original manifest.
Corrected HEAVY SHA-256:
`4ac5de609c97e6ceff3c63bbc1d35855e195fe43128addfde72592420478a85f`.

**F1 closed by independent affected static review.** Resources and storage now
explicitly requires exact identity, retention reason, owner and expiry/release
condition for every retained disposable resource in existing evidence or STATE.
The raw-data and active/uncertain-resource protections remain intact.

The saved `/tmp/newproject-workflow-refresh-check-r2.log` confirms Ruff
formatting/lint and all 77 tests passed in 30.528 seconds. Coverage reuse is valid
for this correction: helper, tests and coverage inputs are unchanged. No check
was executed by REVIEWER. No further substantive finding remains in this focused
review. The separate whole-text inspection is recorded in report187.

**Final-acceptance verdict remains BLOCKED by B1.** There is no source or report
commit, and this closure does not satisfy the requested post-commit audit.
