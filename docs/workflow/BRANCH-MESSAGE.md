# Branch commit messages

Use `<type>: <short description>` for task-branch work commits. Integration
commits and other work committed directly on the designated integration target
follow [MAIN-MESSAGE](MAIN-MESSAGE.md), even when that target is a task branch.
Review reports use `review:` under [REVIEW-COMMIT](REVIEW-COMMIT.md) on any branch.

The task-branch types are:

| Type | Result |
| --- | --- |
| `step` | A stage worth preserving for a separate revert or reuse |
| `fixup` | A correction or refinement of the current stage |
| `docs` | Supporting documentation |
| `review` | An independent review report |
| `log` | Check results, journal entries or status updates |

Choose by the main content, not the author's role. A standalone documentation
stage uses `step:`; a task's specification, implementation and review fixes may
be one stage.
