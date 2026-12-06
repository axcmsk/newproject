# Heavy workflow limits

All roles read this policy before substantive work, on resumption and after a
policy change. Only HUMAN changes standing limits; LEAD records the decision and
DISPATCHER notifies active roles. Numeric defaults are policy, not usage samples.
No exception from another project is inherited. The default workflow applies
unless HUMAN explicitly enables [non-stop mode](#non-stop-mode) for the current
chat. Reserve and measurement rules apply in both modes.

## Weekly allowance

Use the main weekly Work/Codex allowance, identified by its window and reset:
remaining = 100 - usedPercent. Do not substitute shorter windows, credits or
model-specific reserves. An unavailable measurement is unknown, never zero cost.

| Remaining | Action |
| --- | --- |
| Above 30% | Continue authorized work |
| Above 25%, up to 30% | Preserve work and park |
| 25% or less | Stop substantive work immediately; preserve only for safety |
| Unknown | Pause substantive work and obtain a sample or explicit HUMAN override |

Check before substantial work, expensive runs/delegation and meaningful
checkpoints. Record actual observation time, source, window/reset and references;
carry old samples honestly, never relabel them fresh. Workers unable to read
usage ask DISPATCHER; if it is also unavailable, escalate to HUMAN through LEAD.
Reading policy, recording an idle checkpoint and requesting a measurement are
permitted while unknown. Do not poll continuously, estimate usage from tokens,
change models or redeem credits to evade a stop.

Resume only when either condition holds:

- Resumption is requested and the remaining weekly allowance is above 30%.
- HUMAN explicitly overrides this resumption rule.

Other stops still apply. A new sample alone does not authorize automatic resumption.

## Stage budget

Before a bounded stage, save its baseline sample. At checkpoints and completion,
compare starting remaining minus current remaining in the same weekly window.
A decline of **15 percentage points or more** stops further substantive work and
requires LEAD assessment. Apply the stage stop and weekly reserves independently,
using the stricter boundary.

A stage includes implementation, agents, reviews, corrections and recovery through
acceptance and integration into the designated target. Retries, new contexts or
renamed findings do not reset it. Preserve
baseline and cumulative samples. Across resets/discontinuities start a comparable
segment, keep prior observations and disclose incomplete totals; do not erase a
previously triggered stop or invent gap usage. Shared allowance decline is not
an exact task bill; other activity does not cancel the threshold.

At a stage stop, LEAD assesses progress, uncertainty, blockers and repeated work,
then proposes continuing, narrowing or stopping. Resume only with HUMAN agreement,
or within an already explicit scoped extension grant. Record scope, reason and
additional allowance before using such a grant. DISPATCHER records and enforces
extensions but cannot grant them; weekly reserves remain binding unless explicitly
overridden. The default workflow grants no extensions. Explicitly enabling
non-stop mode grants only the bounded continuation authority below.

## Stops and repeated blockers

In the default mode, after **three unsuccessful rounds on the same blocker**,
stop affected work and escalate through LEAD to HUMAN. Agent changes, corrections and renamed findings
do not reset the count. Preserve closed findings unless contrary evidence appears.

On any stop, notify active roles; start no further substantive work, delegation
or final verification campaign. Let active operations reach a known safe boundary;
retain handles and evidence, never abandon/duplicate them or replay an uncertain
operation. DISPATCHER records the stop, sample references, retained resources and
next action in STATE and the journal. Safety preservation is not permission for
new product work or destructive cleanup.

## Non-stop mode

Only HUMAN may explicitly enable non-stop mode for the current chat. Do not infer
it from urgency, a request to finish autonomously, file presence or another chat's
setting. Do not persist the
mode as a project default or put it in STATE by default. When delegating work,
LEAD passes the explicit grant and its scope to workers for that assignment only;
other chats do not inherit it automatically. If HUMAN disables the mode, return
to the default rules without resetting consumption or attempt counts, and apply
any stop already reached under those rules.

This mode replaces only default stage-budget continuation, failed-attempt
escalation and the agreement procedure for verification deviations described in
[HEAVY](HEAVY.md#verification-deviations). Scope, phase releases, independent review,
approval controls, weekly reserves and the unknown-allowance pause remain binding.
Enabling the mode is not permission to resume an existing reserve stop.

A pause for analysis or review stops the affected execution, not analysis or
coordination. LEAD completes the assessment and required independent review, then
resumes authorized work once the continuation conditions are met. A progress
report does not require HUMAN acknowledgement. Wait for HUMAN only for a material
decision or mandatory escalation; all other scope, approval and stop rules above
remain binding.

### Budget continuation

At the initial 15-percentage-point stage threshold and each extension's exhaustion,
LEAD pauses substantive work for an in-depth assessment of progress, obstacles,
repeated work and next steps. Explain the needed method change or why the current
approach remains justified.

LEAD may then grant up to 15 additional percentage points without consulting
HUMAN. Before resuming, record the rationale, bounded next steps, current allowance
and next stopping threshold. Preserve the original baseline and cumulative
consumption. DISPATCHER records and enforces the extension. There is no fixed
extension count while continuation remains justified and reserves permit it;
an extension overrides no other stop, including attempt limits.

### Failed attempts

1. After three unsuccessful attempts at a bounded step, pause affected work for
   in-depth analysis and independent review of the full remaining path:
   prerequisites, dependencies, environment, success criteria and cleanup.
   Only after this review resolves blockers may up to three further attempts
   proceed without HUMAN escalation, subject to the conditions below.
2. Before each later attempt, record new evidence, lessons, what changed and why
   a different outcome is expected. Update the analysis, reusing valid conclusions.
   Apply PROCESS's retry and uncertain-operation rules throughout.
3. After six unsuccessful attempts, stop the step and report causes, results,
   options and a recommendation to HUMAN. Further attempts require explicit HUMAN
   authorization with a new finite limit. The same analysis rules apply; reaching
   that limit requires another HUMAN decision.
4. Preserve the count until the step succeeds. Changes in error, agent, approach,
   name or subdivision do not reset it.

Stop and escalate earlier if no justified next action remains or continuation
requires a material decision on approach, authority, scope or cost beyond this
grant. At every pause or stop, preserve work, evidence, safe boundaries and recovery
handles under the stop procedure above. Continue independent authorized work only
when no budget, reserve or other applicable stop covers it.
