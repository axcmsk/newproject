# Project creation

## Approved user intent

Provide `python3 newproject.py [--heavy] [--lang {go,python}] NAME` to create a sibling of this
repository from template/base, optionally composed with template/heavy, and
initialize Git on main without a commit.
The user approved the boundaries below and specifically requested extensive tests.

## Contract

- Resolve the repository from the script location, independently of working directory.
  NAME is one directory name, never an absolute or nested path. Reject empty names,
  `.`/`..`, either path separator and control characters. Names with spaces and
  Unicode are supported; shell metacharacters must never be evaluated.
- Accept a nonexistent target, an existing empty directory, or a directory containing
  only its own real `.git` directory for an empty non-bare repository. Reject files,
  target symlinks (including broken links), `.git` symlinks/files, malformed repositories,
  repositories with commits/refs or staged entries, and any other target contents.
  A repository discovered in a parent is not the target's repository.
- On success the target contains the template tree, `tools/agents/merge.py`,
  `tools/agents/review_commit.py` and its own Git repository,
  on an unborn `main` branch, without staged entries, commits or remotes added by
  this program. Preserve pre-existing Git configuration. Changing the unborn branch
  name to main is intended. Never delete existing user files or Git history.
- Validate arguments, source tree, target state and Git availability before target
  mutation. Each selected source layer must be a nonempty real directory containing only
  regular files/directories; reject symlinks, special entries and any `.git` entry.
  The containing template directory must also be real.
  Copy hidden template files too. Apart from the workflow helpers specified below,
  do not copy repository history, worklogs, generator,
  caches or personal sibling `common` files unless actually part of the template.
- Use standard-library Python only, with a documented minimum version. Invoke Git
  without a shell and isolate Git operations from inherited GIT_* overrides that
  could redirect repository/index/config operations. Do not change global Git config.
- Repeated invocation after success fails clearly without changing existing content.
  Return zero on successful creation or requested help, nonzero on refusal/failure, with useful diagnostics
  including target path and any partial state left after mutation for creation errors.
  Argument syntax errors use the standard parser diagnostics described below. No automatic
  recursive rollback or deletion of pre-existing directories. Failures before
  mutation leave the target unchanged. Concurrent hostile filesystem replacement
  is outside scope, but do not overwrite files that appear during copying.
- No initial commit, push, publication, dependency install or interactive prompt.

## Variant composition

The common source is `template/base/`; `template/heavy/` contains only additions.
Normal creation uses base and does not inspect or require heavy. Heavy
creation preflights both layers, merging shared directories but refusing any
file/file or file/directory conflict before target mutation. Output has no layer
wrapper directories. All regular payload bytes/modes are preserved.

Use standard-library `argparse` with one required positional NAME, a boolean
`--heavy` flag, optional `--lang` with choices `go` and `python`, and standard
`-h`/`--help`. Options may precede or follow NAME. Retain normal argparse
option/terminator behavior, including repeated
boolean flags and last-value selection for repeated --lang; do not implement special compatibility for dash-prefixed names
or add a separate ban on such names. `--` remains available as the standard
terminator. Missing/extra arguments and unknown options use argparse's normal
usage/error output and exit status 2, before template/Git/target operations.
Help prints usage and exits 0 without requiring templates or Git and without
creating a target. Domain validation of NAME and all creation safeguards remain
unchanged; creation/domain failures retain the existing diagnostics and status.

Heavy requires `template/heavy/AGENTS.add.md` and base/AGENTS.md as nonempty
UTF-8 regular files. During preflight, prepare output AGENTS.md as base text
with trailing newlines removed, two newlines, fragment text with trailing
newlines removed and one final newline; retain base mode. The fragment is not
copied to output. A base root entry named AGENTS.add.md is reserved and refused
for heavy generation. Every other collision is an error; no general overwrite
or templating mechanism is provided. A malformed fragment refuses before mutation.

Generated heavy AGENTS explicitly selects HEAVY.md and LIMITS.md. No runtime
file-existence check selects a mode. Both variants start on unborn main; heavy
task branches are a subsequent workflow obligation, not a generator side effect.
Heavy payload includes workflow/checkpoint/limit/journal documents, an empty
journal and the standalone journal writer. It contains no DiBBS history, active
state, fixture permissions or exception grants. The writer requires POSIX flock
for append, but its schema/help and the generator remain platform-independent
within their documented Python/Git requirements.

## Language starter files

Absent --lang preserves neutral generation and does not inspect examples/.
The selected source is examples/go/ or examples/python/, independently of
--heavy. These are authoritative copyable starter files, intended for local
adaptation, not a generated application. Do not create code, module metadata
or install dependencies. Unknown languages or missing option values are
argparse errors before mutation; help does not need these source directories.

For a selected language, require a real examples directory and apply the same
real, nonempty layer and entry validation as base/heavy to the selected source.
Unselected language sources are irrelevant. Add language entries after base
and optional heavy, merging directories and rejecting every file collision
before mutation, including workflow helper reserved paths. Preserve payload
bytes/modes and copy hidden files directly into the project root. Language
payload cannot override AGENTS or change heavy composition.

Go includes Makefile, .golangci.yml, .gitignore and docs/LANGUAGE.md. Python
includes Makefile, ruff.toml, .coveragerc, .gitignore and docs/LANGUAGE.md.
Python defaults use editable PYTHON_PATHS=. and TEST_DIR=tests, Ruff/coverage
in .venv, standard unittest, and optional JSON/HTML coverage without root
repository-specific paths. The guides document setup and adaptation.

## Shared workflow helpers

Both variants install repository-root `tools/agents/merge.py` and
`tools/agents/review_commit.py` at the same relative paths in the generated project. These are the sole helper
sources; do not duplicate them in template layers or copy other repository tools.
Preserve their bytes and modes.
Resolve them relative to the generator, independently of cwd. During preflight,
require real `tools` and `tools/agents` directories and both readable regular
helper files. Reject missing, symlink or special sources before target mutation. Help and argument
errors do not require these sources.

Selected layers may contribute `tools` and `tools/agents` directories and other
files beneath them, but must not supply either helper path (file or directory)
or a non-directory entry at either ancestor path. Refuse these collisions before
target mutation. Use exclusive file creation as for template payloads; report partial state on later copy failures.

Both variants receive the common MERGE, MAIN-MESSAGE and BRANCH-MESSAGE guides
from base, with links from PROJECT-RULES, PROCESS and LEAD. Normal keeps optional
task branches; heavy requires them and delegates merging to the common procedure.
The helper defaults to main and accepts an explicit local target with --target;
it may squash into that target while preserving the source branch and reviewed
commits. No new HUMAN merge-approval gate or duplicated mode-selection rules.
Both variants also receive REVIEW-COMMIT and its links from REVIEWER and PROCESS.
REVIEWER may run the report helper only to save its assigned reports; review
remains static and executable checks remain DEVELOPER-owned.
Generation itself never runs either helper or creates commits/task branches.

## Required verification

Use isolated temporary directories and controlled Git configuration for tests;
never create real sibling projects during checks. Exercise the actual CLI and real
Git for success and repository-state checks, and focused injection for failures.
Cover new and empty targets; initialized empty repo (including non-main branch);
working-directory independence; exact copied content; main/unborn/unstaged state;
invalid names, Unicode/spaces/metacharacters; nonempty target and repeated run;
file/symlink/broken-link targets; inherited parent repo; existing commits, staged
entries, refs, bare/malformed Git, `.git` file/link; absent/invalid template;
missing Git and Git-init/copy failures; preservation of existing content/config;
Git environment isolation; no partial writes on preflight refusals and useful
partial-state diagnostics. Assertions must check state and intended failure
reason, not merely exit status. Run the complete suite and record commands,
Python/Git versions, tested source identity, results and limitations.

Also cover both CLI flag positions, standard help and argument errors without
mutation, -- termination without custom dash-name handling, repeated boolean
flags, argument refusal, missing/invalid selected layers and normal independence from
heavy, shared directory union, file/file and ancestor collisions, exact AGENTS
composition and fragment exclusion, mode preservation, real-template normal and
heavy generation, and installed journal default-path behavior from another cwd.
Journal tests use synthetic history and temporary logs, including validation,
corrections, malformed history preservation, unsupported locking, concurrent
appends and duplicate-ID races. Never read or modify a real work journal.

Verify both installed helpers' bytes/modes and shared guides in both variants.
Exercise an actual merge with the installed merge helper in each generated variant,
checking the result, message and preserved source. Cover missing/invalid/unreadable
helper sources, selected-layer path collisions, allowed shared tools directories,
normal independence from heavy, help without helper, and copy-time refusal without
overwrite. Exercise the installed report helper in both variants after bootstrap:
commit a report against pinned HEAD, verify its sole parent, exact report-only
change, returned hash and clean state; refuse an unrelated dirty file unchanged.
Verify unrelated root tools are not installed. Preserve all existing tests and
README checks.
