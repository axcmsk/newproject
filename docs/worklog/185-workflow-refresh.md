# Workflow refresh from DiBBS

## Direct-route brief

HUMAN requested all useful improvements identified in the conversation, including
commit-message compliance and integration into a designated target rather than
necessarily main. HUMAN also requires a fresh whole-text duplication/contradiction
pass after the implementation commit and independent review.

Baseline: `83c927f2686fbf69b1600ae06b8b19cc098969ac`, clean main, one commit ahead
of origin/main. Integration target for this task: main. DiBBS reference:
`2fe4e012f47ea737683d94b3b87784772a9c3b8a`, AGENTS and
`docs/workflow/{PROCESS,RUNTIME,LIMITS,MERGE}.md`. DiBBS stays read-only.

LEAD owns direct implementation, checks and corrections. Reserve independent
REVIEWER reports `186-workflow-refresh-review.md` and
`187-workflow-whole-text-review.md` in this directory. REVIEWER uses the required
`gpt-6-astra/high` settings and static review only.

Scope and acceptance:

1. Keep common root/base policy aligned. Import concise inter-agent communication,
   autonomous dispatcher progression, and entry-point commit-message reading and
   precommit compliance. Preserve report-commit ownership and its prefix exception.
2. Make automated tests the default, distinguish manual launch from non-automated
   verification, preserve exception records and required-check deviation controls.
   Never repeat an irreversible operation solely for verification; still verify
   its actual outcome using evidence and safe checks.
3. Close accepted stages with local integration into the designated target in the
   same stage/budget. Default to main, allow a recorded alternative, preserve
   branch-retention requests and blockers. No push/deployment/deletion authority.
4. Support explicit existing local targets in the merge helper with optional
   --target (default main). Preserve mode selection, source history, clean-worktree,
   checked-out-target, Git-hook and failure-state guarantees. Update its contract,
   usage and meaningful real-Git tests together.
5. Heavy only: check full execution/remaining paths for expensive or environment-
   changing runs and prerequisite failures; reuse valid evidence without mandatory
   rehearsal or readiness work for ordinary lint/small tests.
6. Heavy only: retain concise source-bound results/failures, delete temporary run
   data after acceptance within authorized reviewed cleanup, and preserve narrow
   retention reasons/owners/release conditions, active/uncertain operations and
   independent backup/cache requirements. No imported DiBBS resource authority.
7. Heavy only: analysis/review pauses do not require acknowledgement before
   authorized non-stop continuation. Preserve unknown-usage stops, reserves,
   review, scope, approvals, retry counts and all existing numeric limits/models.

Root remains normal; heavy is a template deliverable, not an active task mode.
No changes to personal sibling instructions, historical worklogs, generated
external projects or unrelated code. Use make check, configured coverage for
the helper change, whitespace and Markdown-link/policy inspection. Then commit
reviewable inputs, obtain independent review, and perform HUMAN's requested
whole-text pass over current root/base/heavy rules plus affected usage/contracts.
Any resulting source correction needs affected checks and review.

## Access limitation

Creating codex/workflow-refresh was refused: Git could not create its ref lock
under the repository's .git (Operation not permitted). No branch was created;
HEAD remains at the baseline. This chat cannot request expanded filesystem
access. Do not retry through alternate metadata paths or bypass the restriction.
Preparation and verification may proceed. Required committed review inputs,
report commits and integration remain blocked until access changes. A preliminary
review of a frozen working-tree snapshot is not independent final acceptance.

## Verification

- `make reformat`: two Python files reformatted, seven unchanged.
- `make check`: exit 0; Ruff format (nine files) and lint passed;
  all 77 tests passed in 30.453s. Log:
  `/tmp/newproject-workflow-refresh-check.log`.
- `make test-coverage`: exit 0; all 77 tests passed, HTML and JSON generated.
  `coverage.json` is the primary machine-readable review input;
  `htmlcov/index.html` is supplementary. Merge helper: 86/88 executable lines
  (97.73%); uncovered lines 61 and 101 are existing concurrent-tip/topology guards.
  Overall 618/650 (95.08%); no coverage threshold or full correctness claim.
  Log: `/tmp/newproject-workflow-refresh-coverage.log`.
- `git diff --check`: passed.
- Compared all eleven common root/base Markdown pairs: equal except the established
  root-specific PROJECT-RULES preamble. Inspected new relative link destinations
  and stage-closeout anchors in root, base and composed heavy paths.
- Versions: Python 3.15.2, Git 2.54.0.

Frozen snapshot manifest: `/tmp/newproject-workflow-refresh-snapshot.json` contains
the baseline, SHA-256 of every tracked review input in the current rule corpus,
affected contracts, helper/tests and coverage input, plus this brief. The manifest
is a working-tree identity, not a commit or acceptance. Required Git writes remain
blocked; independent preliminary review may identify defects but cannot satisfy
the committed-input acceptance gate. The requested post-commit whole-text pass
also remains pending until Git access is restored.

## Preliminary review correction

Review186 F1 found that the revised storage wording retained release records for
raw files but omitted the previous general retained-resource obligation. Restored
exact identity, retention reason, owner and expiry/release condition for every
retained disposable resource in HEAVY Resources and storage.

`make check` passed again after this correction: Ruff format/lint and all 77 tests,
30.528s, exit 0. Log: `/tmp/newproject-workflow-refresh-check-r2.log`.
`git diff --check` passed. Coverage is reused: helper, tests and coverage inputs
are unchanged. Corrected snapshot:
`/tmp/newproject-workflow-refresh-snapshot-r2.json`.

While Git access is unavailable, an additional preliminary full-corpus inspection
may identify duplication or contradictions after Review186. It does not replace
HUMAN's requested pass after the actual source commit and final review.

## Whole-text preliminary corrections

Review187 identified W1 (task-branch versus integration-target message precedence)
and W2 (the heavy stage definition still ended at acceptance). Root/base
BRANCH-MESSAGE now names the integration/target exceptions and report rule;
PROJECT-RULES routes only other task-branch work to BRANCH-MESSAGE. LIMITS now
explicitly includes acceptance and integration in the same stage. Numeric limits,
stop conditions and merge-mode selection are unchanged.

`make check` passed on this corrected source: Ruff format/lint and all 77 tests,
28.395s, exit 0. Log: `/tmp/newproject-workflow-refresh-check-r3.log`.
`git diff --check` passed. Helper/tests remain unchanged, so the existing coverage
report remains applicable. Final preliminary snapshot:
`/tmp/newproject-workflow-refresh-snapshot-r3.json`.

Pending access-dependent sequence: create the requested task branch without
discarding current changes, commit the checked source and this brief, complete
independent committed-input review and commit its reports, then repeat the
whole-text pass after that sequence. Fix and review any new findings before
integration into main. Preserve the existing ahead-of-origin commit; no push is
authorized. The uncommitted reports186/187 preserve preliminary rounds and do not
close these gates. Do not retry Git writes without evidence that access changed.
