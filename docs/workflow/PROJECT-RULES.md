# Project rules

## Repository purpose

This repository maintains common defaults in `template/base/` and an additive
heavy variant in `template/heavy/`. Its own workflow remains normal. Root
`AGENTS.md` and `docs/workflow/` govern work on this repository. Template rules
are deliverables for future projects; keep root and base shared policy aligned
and document intentional project-specific differences. Heavy adds explicitly
selected rules without replacing the common files.

The repository includes project defaults and `newproject.py`, a standard-library
Python 3.9+ command-line script requiring Git on PATH. Its contract is in
[Project creation](../specs/newproject.md). Setup, usage and checks are maintained
in [README](../../README.md). Run all configured checks with `make check`;
individual commands remain available for diagnosis. Review documentation links
and policy consistency alongside code changes.

## Project configuration

Record confirmed project-specific decisions here as they become known:

- Purpose, intended users, scope and exclusions.
- Authoritative inputs, specifications and generated outputs.
- Runtime, dependencies and supported environments, when applicable.
- Setup and check commands, with references to README where maintained.
- Data formats, compatibility requirements and external integrations.
- Branch, commit, publication and deployment policy, if explicitly established.

An unspecified setting is unknown, not permission to invent a requirement.
Resolve routine implementation details within the authorized task; ask only
when a missing decision materially affects scope, correctness or authority.

## Documentation structure

- `README.md`: purpose, entry points, setup and normal usage.
- `docs/workflow/`: process, roles and this project's rules.
- `docs/specs/`: current behavioral and format specifications, as needed.
- `docs/worklog/`: task briefs, reviews and implementation evidence, as needed.

Keep format details in their specifications rather than duplicating them here.
Create specifications and worklogs only when required or useful; avoid empty
placeholder records. Name each worklog with the next unique three-digit number
and a descriptive suffix, such as `001-parser-task.md`. Do not renumber existing
files. LEAD reserves filenames before parallel work to avoid collisions. The
direct route permits a brief assignment and combined records without separate
handoff documents.

## Working rules

- Preserve supplied facts and useful existing content. Separate verified facts,
  assumptions and examples. Do not invent missing information or outcomes.
- Edit authoritative sources; regenerate derived artifacts using their documented
  process. Identify the source before editing an apparent generated output.
- Update specifications, implementation and affected data together when changing
  a format or behavior. Preserve stable identifiers and compatibility unless
  the task authorizes a migration.
- Preserve unrelated changes. Avoid destructive cleanup or unsolicited rewrites.
- Do not store secrets or unnecessary personal data in source or worklogs.
- Choose meaningful checks proportionate to the change. Follow PROCESS’s check
  ownership and report only checks actually performed.
- Inspect the final diff and record material limitations honestly.

## Check commands

Use the project’s configured check commands, documented in README. Run only
configured checks; do not invent missing tools or settings.

## Git workflow

When the project uses Git, inspect the current branch, working-tree status and
remotes before changing files. Preserve unrelated work and follow the established
repository workflow. Feature branches are optional but useful for multi-step
work, unless project policy requires them. Pull requests are not required.

Under the user's standing instruction, make local checkpoint commits before
review and after corrections, then commit the review report at closeout.
Local integration of accepted results is authorized within the assigned scope;
follow [PROCESS stage closeout](PROCESS.md#stage-closeout). This authorizes no
push, publication, deployment or branch deletion. A checkpoint is not acceptance.

The integration target defaults to `main`; use a different local branch when
HUMAN or the recorded project/task configuration designates it. Record the target
in the task context before implementation. Resolve conflicting designations
before dependent work.

Preserve unrelated work and reviewed commits; do not amend, rebase or otherwise
rewrite reviewed history. When integration requires a merge, LEAD uses
`tools/agents/merge.py` following [MERGE](MERGE.md). The helper may squash the result
on the target branch; preserve the source branch and its reviewed commits.

### Commit messages and ownership

Review reports use `review:` under [REVIEW-COMMIT](REVIEW-COMMIT.md) on any branch.
Integration commits and other commits made directly on the designated target
follow [MAIN-MESSAGE](MAIN-MESSAGE.md), regardless of the target's name.
All other task-branch work commits follow [BRANCH-MESSAGE](BRANCH-MESSAGE.md).

Supporting files need no separate commit. A wrong existing prefix neither blocks
review nor warrants rewriting history.

The assigned writer may commit their own files. They may also commit the exact
files released by other roles. They may not edit another role's files.
Stage explicit permitted paths and check the staged changes. Role-specific write limits still apply.

### Checks, review and commit

Use this order: finish changes, pass configured checks, commit the reviewable
inputs, obtain independent review, then commit the review report. Apply this to
specifications and process documents as well as code. Corrections require a new
checked commit and review of the affected part.

Before submitting work to REVIEWER or making a commit, confirm that the
configured tests, linter and formatting check have passed. Use the documented
commands. This also applies to documentation-only commits. Give REVIEWER the exact commit,
paths and saved check results. A successful formatting run satisfies the
formatting check on the same unchanged inputs.

Record HEAD and allowed report paths at review start; keep HEAD and reviewed
inputs fixed until review completes. REVIEWER then follows its
[report commit rules](roles/REVIEWER.md#report-commits). At handoff, verify that
only the allowed reports were committed on top of the recorded HEAD. This report
commit does not change source acceptance.
Investigate unexpected changes; source corrections return to review unless
covered by explicit conditional acceptance.

Run only checks that are configured for the project; do not add tools just to
satisfy this rule. A configured check that cannot run is a blocker, not an absent
check. Resolve failures or report the blocker before committing.

Check results must cover the inputs being committed. Reuse results while their
inputs are unchanged; rerun affected checks when inputs change. Adding only a
review or check report does not require another run. Record the commands,
outcomes and checked version in the evidence supplied to REVIEWER; a separate
worklog is not required. Follow [PROCESS](PROCESS.md#checks-and-verdicts)
for check ownership; LEAD may also run checks for documentation-only work.
REVIEWER remains static-only.
