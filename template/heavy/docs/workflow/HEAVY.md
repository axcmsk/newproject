# Heavy workflow extension

This project was created with the heavy workflow. Apply the normal
[PROCESS](PROCESS.md), [PROJECT-RULES](PROJECT-RULES.md) and role guides, plus
this extension. The additions below override only the named base provisions;
all other role boundaries, checks and acceptance conditions remain in force.
Explicit HUMAN decisions and higher-priority environment instructions prevail.

## Reading and ownership

All roles read this file and [LIMITS](LIMITS.md) before substantive work, on
resumption and when the policy changes; reuse unchanged inputs in an active
context. Role model settings remain in the base LEAD guide.

- LEAD reads all [STATE](STATE.md) and [TASK-CONTEXT](TASK-CONTEXT.md), owns
  substantive decisions and checkpoint cleanup, and supplies bounded contracts.
- DISPATCHER reads STATE's operational block, TASK-CONTEXT's routing and review
  fields, and [work-log-format](work-log-format.md). It maintains that block and
  the journal under the exclusive writer ownership already required by PROCESS.
- DEVELOPER and REVIEWER read TASK-CONTEXT and their pinned assignment and
  required sources. LEAD includes relevant STATE constraints in the assignment;
  workers need not reconstruct requirements from checkpoint history.

DISPATCHER may run `python3 scripts/workflow/work_log.py append`, `schema` and
`append --help` solely for journal work. This is a narrow exception to the base
execution boundary: it grants no test, validator, code-edit or general runtime
authority. DEVELOPER maintains and tests the tool. REVIEWER remains static-only.

On PROCESS's direct implementation route, LEAD also owns DISPATCHER's heavy
workflow duties: the operational STATE block, journal, allowance samples and
limit enforcement, and operational handoffs. LEAD reads the corresponding
required sources and may use the journal commands above. References to
DISPATCHER in this extension, LIMITS and work-log-format apply to LEAD on that
route. No separate DISPATCHER is required. Exclusive writer ownership, frozen
review inputs and REVIEWER's independent role remain unchanged.

## Task branches and checkpoints

This section replaces the normal optional-branch policy. Use a separate
`codex/<task>` feature branch for each new task or cycle. A newly generated
repository has an unborn main: make one checked bootstrap commit before creating
the first task branch. Bootstrap establishes the reviewed template and initial
project facts; substantive changes to requirements or policy still need review.

Keep main at accepted boundaries and follow [MERGE](MERGE.md) for integration.

## Live checkpoint and recovery

STATE is the sole live checkpoint, not a requirements source. DISPATCHER edits
only the block delimited by `operational-status:start` and `operational-status:end`.
LEAD owns the remainder. Both respect one-writer ownership. Record task/branch,
exact contract/source/review references, owner and next action, blockers, writer
and runtime ownership, sessions/resources, authority, stage baseline and latest
allowance sample references. Never invent observations or successful outcomes.

Update on material transitions: ownership, scope/authority, blockers, session
start/end, parking/resumption or limit boundaries. Combine coincident updates;
unchanged polling does not need a write or commit. Before dependent work, the
checkpoint must identify the accepted contract and permitted action.

On resumption, reconcile relevant Git state, retained sessions and resource
identity with the checkpoint. A saved stopped state is not a live inspection.
Do not start duplicate operations or reset uncertain resources. Preserve handles
and explicit unknowns until their outcomes are established.

LEAD cleans substantive STATE at stage completion when needed, or when it is
stale, bloated or contradictory. Preserve every live constraint in its authoritative
home; retain unresolved gates, permissions, sessions and next action in STATE.
Replace old detail with exact report or commit/path references before removing it.
Do not rewrite historical evidence or reset finding counts. No cosmetic cleanup
campaign or separate checkpoint copy is required at each handoff.

## Operational writes during review

At review start, LEAD may permit DISPATCHER to update the operational block in
`docs/workflow/STATE.md` and append to `docs/workflow/work-log.jsonl` outside the
pinned inputs. State the permitted scope in the assignment. This extends only
the base working-tree allowance; HEAD and reviewed inputs remain fixed, and
REVIEWER still commits reports only. Defer substantive STATE edits until release.

DISPATCHER releases writer ownership before REVIEWER writes and commits its
report. REVIEWER checks the permitted STATE block and journal changes; the helper
checks file preservation and report isolation, not permission or document meaning.
Operational files must be regular tracked files with no staged changes.

Follow [REVIEW-COMMIT](REVIEW-COMMIT.md), replacing its command with:

```sh
python3 tools/agents/review_commit.py --head FULL_HASH -m "review: description" \
  --allow-dirty docs/workflow/STATE.md \
  --allow-dirty docs/workflow/work-log.jsonl \
  docs/worklog/NNN-review.md
```

For each `--allow-dirty` line, check that the file is explicitly permitted and
outside the pinned inputs. Include the line only if both conditions hold.
Do not substitute other paths. If neither file is permitted, use the base command.
The index and reports must end clean; permitted
operational changes remain unstaged and unchanged. Apply the base failure rules,
then return ownership to DISPATCHER for separate operational closeout.

For pinned, unpermitted or other operational paths, buffer facts outside the
repository until release. Report urgent blockers and notify REVIEWER of facts
affecting scope or authority immediately. Operational records remain outside
source acceptance and are committed separately from source and review reports.

## Assignments, journal and stops

Use [TASK-CONTEXT](TASK-CONTEXT.md) in the existing assignment and review, not as
a mandate for extra documents. Send pinned requirements unchanged. Keep the same
worker and reviewer for bounded corrections when practical; replacement contexts
inherit findings, budgets and ownership. Missing operational authority goes to
LEAD; evidence interpretation goes to REVIEWER.

DISPATCHER records meaningful transitions, checks, blockers and budget samples
in the append-only journal using its [format rules](work-log-format.md). Workers
supply compact facts at ordinary handoffs. The journal replaces neither STATE
nor raw verification evidence. The workflow does not require any of the following:

- Polling transcripts.
- Automatic monitoring.
- Extra delegation solely for logging.
- Efficiency reports.

Apply LIMITS independently of acceptance and resource safety. Stop affected work
on a limit, unknown required allowance, repeated blocker or unresolved authority.
Preserve a safe continuation; do not run extra checks merely to finish. A successful
gate needs no repeated HUMAN consent within an already authorized scope.

## Verification deviations

The implementer supplies the facts required by PROCESS's
[verification deviations](PROCESS.md#verification-deviations); the journal owner
records them under the existing writer and review-freeze rules. If the journal is
frozen, preserve facts outside the repository immediately and append them after
release. Report deviations and their disposition to HUMAN even if a substitute
passes.

The base agreement rule applies by default. Only when HUMAN explicitly enables
[non-stop mode](LIMITS.md#non-stop-mode) for the current chat, log the deviation and
continue independent authorized work without waiting for HUMAN. Use an alternative
only within existing scope and review requirements; material requirements changes
still need HUMAN. Disclose a refusal or limitation immediately. This exception
does not waive checks, authorize a substitute by itself or close the affected
acceptance gate; PROCESS's evidence and independent-review requirements still apply.

## Verification evidence and resources

In addition to normal evidence, retain exact source and command/arguments,
tool/runtime versions, available start/end/duration, stdout/stderr, individual
exit/status metadata, meaningful assertions and skipped-check reasons. Preserve
full execution-tool responses and session handles needed to establish terminality.
Keep failure diagnostics and uncertainty. Sanitize secrets and private data;
record any resulting evidentiary limitation rather than retaining credentials.
Commit evidence after the run at the relevant closeout boundary. Evidence and
operational records may be grouped together; REVIEWER commits its report separately.

Before an expensive full sequence, review changed code and assertions using
focused evidence. Run the mandatory cumulative sequence on ready, fixed source.
After a narrow correction, repeat only the affected checks. If the contract or
a concrete integration risk requires the full sequence, run it again.
The base check-before-commit
rule remains applicable; additional execution gates must be explicit in the
reviewed task contract and cannot waive configured precommit checks.

Before an expensive run, the implementer checks changed paths, permissions,
arguments, mounts and expanded evidence names against the actual runner. Trace
transitive imports of mounted tests to their mounted destinations and verify
output-directory ownership and modes. Where the contract permits, finish
preparation and environment checks before creating expiring application sessions;
create sessions just before requests. Setup and service diagnosis must not depend
on a fresh session. Do not refresh or replay an uncertain operation or relax a
product deadline to accommodate the run.

Capture actual runtime versions and guarded target identity while the fixture is
running, before shutdown. Record terminal status, necessary startup-failure logs
and final resource state; do not restart a fixture merely to collect report
versions. Preserve identities and diagnostics without storing secrets.

For containers, databases or retained fixtures, the task must identify authorized
resources, one runtime owner, setup and cleanup boundaries, required identity and
final-state observations, and storage footprint plus headroom. Check free space
on the actual backing filesystem before setup. Worktrees do not isolate a shared
runtime. This template grants no permission over production, historical or
unrelated data, nor any blanket fixture-reset or deletion authority.

At creation, record each disposable resource's exact identity, owner, purpose
and cleanup scope. Review cleanup with setup/verification. Before authorized
cleanup, recheck identity, terminality and consumers (including stopped ones),
and preserve required evidence. Never use global prune, name-prefix-only selection
or force deletion. Retained resources need a reason, owner and release condition;
logs alone do not justify indefinite fixture retention. Preserve active or
uncertain resources until resolved, and report skipped cleanup explicitly.

## Mechanical transformations

For a mechanical transformation, the reviewed brief or specification names the
transformation, preserved properties, equivalence method and required checks.
Retain the old-to-new mapping and full-content comparison; account for file modes,
callers, invocation order, arguments and resets. Normalize only incidental
differences, never behavior. Use proportionate comparisons rather than building a
framework to prove a rename. If equivalence fails, return the affected requirements
or scope to LEAD before dependent execution; ordinary review remains required.
