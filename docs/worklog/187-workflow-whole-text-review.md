# Preliminary whole-text workflow review

## Scope and identity

Independent REVIEWER, static only. Brief: [185-workflow-refresh](185-workflow-refresh.md).
Source: `/tmp/newproject-workflow-refresh-snapshot-r2.json`, SHA-256
`b32695b5a9dd26358eaf731fc10ff50377cf3d9131e8462c6e1374d0f2e2f48f`;
all 36 manifest files match. HEAD remains
`83c927f2686fbf69b1600ae06b8b19cc098969ac`.

Read the full current 32-file Markdown corpus: root AGENTS, README, all
`docs/workflow/*.md` and role guides, complete base/heavy Markdown, and
`docs/specs/{merge,newproject}.md`. Considered base/heavy in their generated
composition, with helper/usage behavior and [review186](186-workflow-refresh-review.md)
as supporting evidence. Identical root/base files were compared as delivery
copies; the root-specific PROJECT-RULES introduction is intentional.

This inspection occurred before any source commit. It is useful preliminary
work, **not HUMAN's requested post-commit whole-text audit**. That audit, final
committed-input review, report commits and integration remain pending. No
execution, Git write, permission override or workaround occurred.

## Verdict

**BLOCKED** for final acceptance by review186 B1. Substantive preliminary
disposition: **CHANGES_REQUESTED** for W1. W2 is a nonblocking clarity correction.
No conditional acceptance or delegated closure. LEAD owns the corrections and
checks; REVIEWER must inspect the affected delta.

### W1 — Make target-branch message precedence unambiguous

Location: root/base `docs/workflow/BRANCH-MESSAGE.md:3` and
`docs/workflow/PROJECT-RULES.md`, Commit messages and ownership.

BRANCH-MESSAGE applies its prefixes to all task-branch work/report commits.
PROJECT-RULES likewise routes other task-branch work to that guide, then routes
integration commits and commits on the designated target to MAIN-MESSAGE.
With a task branch designated as the target, those categories overlap. For
example, an ordinary behavior change directly on a designated `codex/release`
target can select either `step:` or `feat:` depending on the entry point.
MAIN-MESSAGE makes the intended target behavior clear, but the competing routing
sentences do not state their exception.

This ambiguity is newly exposed by arbitrary designated targets; it is not a
reason to rewrite existing commit history. Closure: make routing consistent in
root and base: reports always follow REVIEW-COMMIT; other commits on the
designated target follow MAIN-MESSAGE; other task-branch work follows
BRANCH-MESSAGE. A brief exception/cross-reference is sufficient. Preserve
report-prefix ownership and existing mechanical merge-mode behavior.

### W2 — Align the heavy budget description with stage closeout

Location: `template/heavy/docs/workflow/LIMITS.md:46–47`, versus root/base
PROCESS Stage closeout.

LIMITS still describes a stage as continuing "through acceptance", while PROCESS
now explicitly includes integration in that same stage and budget. PROCESS is
clear enough to prevent integration from being exempted; this is a stale
boundary description rather than a separate authorized exception. The ambiguity
arises from the new closeout rule interacting with existing wording.

Recommended minimal correction: name acceptance and integration/closeout in the
stage definition. Preserve cumulative samples, all numeric thresholds, stop
rules and the prohibition on resetting the stage. This is nonblocking wording
alignment, not a new budget rule.

## Duplication and consistency conclusions

No additional material contradiction or harmful duplication was identified.
Root/base duplication is required delivery alignment. Role-entry reminders
point to authoritative procedures and retain useful local responsibilities;
removing them wholesale would reduce discoverability. Heavy additions name
specific base exceptions for operational writes, direct-route duties, limits
and verification deviations. These are purposeful refinements.

The corpus consistently separates source/review ownership, report-only commits,
frozen inputs, runtime authority, required checks and conditional closure.
Main-target defaults and explicit targets match the helper/usage contract.
Launch readiness and storage safeguards remain heavy-only; personal sibling
instructions and external-project permissions are not imported. Existing
bootstrap-main wording matches the generator's unborn-main contract. Focused
links resolve in root/base and composed heavy paths.

Saved r2 check evidence and unchanged helper coverage are recorded in review186;
REVIEWER did not rerun them. F1 is closed there. No broader rewrite or new
procedure is requested. LEAD has agreed to address W1 and W2 together, then
supply checked source for affected review. Report writer ownership is released.

## Affected review, round 3

Reviewed only the W1/W2 correction and updated brief, identified by
`/tmp/newproject-workflow-refresh-snapshot-r3.json`, SHA-256
`2bad256770862a60993773641f5e90c551b86c22788a2a5ea78f80beca17f733`.
All 36 manifest hashes match. Relative to r2, changed inputs are exactly root/base
BRANCH-MESSAGE and PROJECT-RULES, heavy LIMITS, and brief185. Common root/base
content remains aligned; helper, tests and coverage are unchanged.

**W1 closed by independent affected static review.** Both entry points now route
reports to REVIEW-COMMIT, integration/target commits to MAIN-MESSAGE (explicitly
including a designated task branch), and all other task-branch work to
BRANCH-MESSAGE. The existing message types and merge-mode selection are preserved.

**W2 closed.** LIMITS now includes acceptance and integration into the designated
target in the same stage. Numeric limits, cumulative accounting and stopping
conditions remain unchanged.

The saved `/tmp/newproject-workflow-refresh-check-r3.log` confirms Ruff
formatting/lint and 77 tests passed in 28.395 seconds. The brief records successful
whitespace checking. Existing coverage remains applicable to unchanged code.
REVIEWER ran no tests, full-corpus re-audit or Git mutation during this followup.

No substantive preliminary finding remains open. **Final-acceptance verdict
remains BLOCKED by review186 B1.** There are still no source/report commits;
this affected review cannot satisfy HUMAN's requested post-commit whole-text
pass. The access-dependent sequence in brief185 remains pending. Writer ownership
of report187 is released to LEAD.
