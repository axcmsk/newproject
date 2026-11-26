# DiBBS rules in project templates

## Direct-route brief

HUMAN authorized all six proposed base additions and the heavy additions, with
non-stop available only when explicitly enabled for a particular chat. LEAD owns
implementation and checks; independent REVIEWER owns only its reserved report
`docs/worklog/184-dibbs-template-rules-review.md`. No runtime or external publication.

Baseline: `654e9c3a2c46df45d08dcdf24db617f398f57fc1`.
Reference: DiBBS `99d20acc9d4a9a792ba21f3469cfa1de3a0a93dd`, `AGENTS.md` and
`docs/workflow/{PROCESS,LIMITS,RUNTIME}.md`. DiBBS is read-only source material;
its project-specific permissions, 3%/1% reserves and product rules are not imported.

Required outcomes:

1. Base: disclose and authorize verification deviations, retaining open gates
   and reporting unverified properties even when substitute checks pass.
2. Base: justify retries by a correction, hypothesis or evidence of transience;
   preserve the prohibition on replaying uncertain operations.
3. Base: prove the minimal real integration early, with requirement-based assertions,
   corrected and normal paths, and refusal tests reaching the intended guard.
4. Base: separate product, launch and capture failures; establish what ran before
   recovery and fix recurring harness defects in maintained shared support.
5. Base: exempt review reports and operational closeout records from recursive
   review without letting them introduce new authority or unreviewed policy.
6. Base: resolve personal instructions beside the primary project, including
   linked worktrees.
7. Heavy: prepare expensive runs before expiring sessions, verify mounts/imports
   and output permissions, collect live versions before shutdown, preserve failures.
8. Heavy: define mechanical transformations, equivalence and preserved properties
   without erasing behavioral differences or creating unnecessary frameworks.
9. Heavy: explicit per-chat non-stop grant, delegated only within that assignment;
   no automatic activation or project default. Preserve reserves 30%/25%, unknown
   usage pause, scope, approvals and review. Permit assessed stage extensions of
   up to 15 points, independent analysis/review after three failed attempts, stop
   after six unless HUMAN grants a further finite limit. Counts survive mode
   changes. Deviation logging grants no replacement-check acceptance.

Keep shared root AGENTS/PROCESS aligned with base. The root project stays normal;
heavy mode is a deliverable and is not enabled for this task. No changes to runtime
code, journal schema, existing projects or historical records. Preserve existing
configured checks. Validate using `make check`, whitespace and Markdown-link/policy
inspection, then commit inputs and obtain independent result review before relying
on changed authority. Do not merge or push as part of this task.

## Evidence

Checked final source files on `codex/dibbs-template-rules` before the input commit:

- Initial `make check`: Ruff format/lint passed; 75 tests ran, 21 failures caused
  by inherited Sites `GIT_CONFIG_*` overrides being refused by review_commit.py.
  Full failure log: `/tmp/newproject-dibbs-check.log`.
- Repeated the unchanged `make check` command via Python subprocess with only
  `GIT_CONFIG_*` removed from its environment. These inherited keys configured
  Sites credential/HTTP behavior, not repository hooks. No source, tests or
  assertions were changed to fix this environment issue. Ruff format (9 files),
  lint and all 75 tests passed; exit 0, test duration 30.716s.
  Full successful log: `/tmp/newproject-dibbs-check-clean.log`.
- `git diff --check`: passed.
- `cmp AGENTS.md template/base/AGENTS.md` and
  `cmp docs/workflow/PROCESS.md template/base/docs/workflow/PROCESS.md`: equal.
- Inspected changed Markdown links: new anchors resolve in composed heavy output
  (PROCESS verification-deviations, HEAVY verification-deviations, LIMITS non-stop-mode).
  No removed headings or changed existing link destinations.
- Inspected policy consistency: shared root/base rules match; heavy overrides only
  the named default procedures and retains 30%/25% reserves and existing controls.

Source content SHA-256 at successful check completion:

- `AGENTS.md`: `bebb835f9488c4e45963466f209734b3eb7c216dab824e051acdb6efa0c5a3a4`
- `docs/workflow/PROCESS.md`: `06f5eb38f661accfc17e56c7486d1a39a28a5d84a3949c093b345f4aef6d53ba`
- `template/base/AGENTS.md`: `bebb835f9488c4e45963466f209734b3eb7c216dab824e051acdb6efa0c5a3a4`
- `template/base/docs/workflow/PROCESS.md`: `06f5eb38f661accfc17e56c7486d1a39a28a5d84a3949c093b345f4aef6d53ba`
- `template/heavy/docs/workflow/HEAVY.md`: `da9a2963a8c7b9a1745e06cb8e7ba1c6fdb57a751746c3594e7a714639561ceb`
- `template/heavy/docs/workflow/LIMITS.md`: `0933cbf5091b71123cdcc42067f4d2f16f9ca94df0e7a0627f7bd6dcd70fc5af`

Independent result review is pending. No new authority used before acceptance.

