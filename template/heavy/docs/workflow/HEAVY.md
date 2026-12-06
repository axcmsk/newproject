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

Keep the designated integration target at accepted boundaries and follow
[PROCESS stage closeout](PROCESS.md#stage-closeout). Record pending integration
and its reason in STATE when closeout is blocked.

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

Apply PROCESS's evidence requirements. Until execution is terminal and its result
is accepted, preserve full execution-tool responses, session handles and failure
diagnostics needed to establish the outcome. Sanitize secrets and private data;
record any resulting evidentiary limitation rather than retaining credentials.
Keep concise source-bound results and failures in Git, including the actual
outcome of an irreversible operation. Commit evidence after the run at the
relevant closeout boundary. Evidence and operational records may be grouped
together; REVIEWER commits its report separately. After acceptance, use the
storage rules below for temporary data.

Before an expensive full sequence, review changed code and assertions using
focused evidence. Run the mandatory cumulative sequence on ready, fixed source.
After a narrow correction, repeat only the affected checks. If the contract or
a concrete integration risk requires the full sequence, run it again.
The base check-before-commit
rule remains applicable; additional execution gates must be explicit in the
reviewed task contract and cannot waive configured precommit checks.

### Launch readiness

Before the first expensive or environment-changing run of a scenario, the
implementer checks prerequisites for the full execution path, including failure
handling and cleanup. After material environment or launch-method changes, check
the full remaining path before the next run. If a run reveals a missing
prerequisite, check the full remaining path before retrying.

Check inputs, tools, directory permissions, available space, execution mode,
observable outcomes and safe termination. Record the assessment in existing task
documentation, or a brief execution note if none exists. Resolve known gaps
before launch; identify uncertainties that require execution. Reuse valid evidence
and use targeted checks where needed. No separate checklist or rehearsal is
required. Routine lint or small test runs need no additional readiness check.

As part of this assessment, check changed paths, permissions,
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

### Resources and storage

For containers, databases or retained fixtures, the task must identify authorized
resources, one runtime owner, setup and cleanup boundaries, required identity and
final-state observations, and storage footprint plus headroom. Check free space
on the actual backing filesystem before setup. Worktrees do not isolate a shared
runtime. This template grants no permission over production, historical or
unrelated data, nor any blanket fixture-reset or deletion authority.

At creation, record each disposable resource's exact identity, owner, purpose
and cleanup scope. Include routine cleanup in the reviewed setup/verification
plan; execution within that authorized scope needs no fresh permission or review.
For accumulated cleanup outside that scope, obtain review of an exact deletion
manifest and finite procedure before execution, plus any missing authority.

After acceptance, delete temporary test data, raw captures and redundant exports
within the authorized cleanup scope. Do not duplicate results already preserved
in Git. Record disposal without rewriting earlier outcomes.

Retain raw data only for an unresolved investigation, an active operation or a
specific continuing verification need. Name the minimum files, reason, owner and
expiry or release condition. Historical references, hashes or uncertainty about
an old outcome do not require perpetual storage once diagnostic evidence and
terminality are sufficient. Preserve active or uncertain resources until resolved;
never remove data or credentials still needed by an active fixture.

Real-data backups follow their recovery requirements. Manage build dependencies
and caches separately for reproducibility and current use.

Immediately before deletion, recheck exact identity, terminality and consumers
(including stopped ones), and preserve required evidence. Never use global prune,
name-prefix-only selection or force deletion. An unused image is not automatically
disposable. Retain and report changed or unverified resources. Record cleanup,
skipped cleanup and the backing filesystem's free space before and after.
For every retained disposable resource, record its exact identity, retention
reason, owner and expiry or release condition in the existing task evidence or
STATE.

## Mechanical transformations

For a mechanical transformation, the reviewed brief or specification names the
transformation, preserved properties, equivalence method and required checks.
Retain the old-to-new mapping and full-content comparison; account for file modes,
callers, invocation order, arguments and resets. Normalize only incidental
differences, never behavior. Use proportionate comparisons rather than building a
framework to prove a rename. If equivalence fails, return the affected requirements
or scope to LEAD before dependent execution; ordinary review remains required.
