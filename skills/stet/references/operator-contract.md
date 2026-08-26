# Operator Contract

Every Stet answer should be legible in one scan. This document defines the
shared terminal receipt format, next-step recommendations, and error handling
that all flows inherit. The top-level skill defines the agent-facing
optimization interface; this file defines how to project that machine contract
back to a human operator.

## Machine Contract vs Human Receipt

- `Trial Result`: canonical completed-trial object, persisted at
  `eval_report.v1.json` and emitted by `stet eval report --json`
- `status`: canonical active health/check-in object from
  `stet eval status --json`
- `terminal receipt`: compact text projection for humans in chat

Use Trial Results and status JSON for machine consumption. Use terminal
receipts to summarize the result in one scan for the operator.

For the default agent-to-customer or Create Benchmark handoff, expose only the
typed `status`, `result`, and `action` projection. Keep Factory manifests,
Managed packets, grader receipts, authority paths, and internal lifecycle
vocabulary out of this projection. If the customer explicitly asks to inspect
evidence, provide a separate audit-only drilldown; never add those internals to
the three-field projection. The projection reads canonical status and Trial
Result state; it never replaces those artifacts or reconstructs their verdict.

Preserve the projection's exact value vocabulary when relaying it in a
machine-shaped response:

- `status`: `working`, `recovering`, `complete`, or `needs_action`
- `result`: `pending`, `unavailable`, `promote`, `hold`, `rollback`, or `inspect`
- `action`: `wait`, `deploy_candidate`, `keep_current`, `revert_change`,
  `review_result`, or `resolve_blocker`

The agent owns interpretation. A completed run, failed run, inspect-state run,
or check-in is not finished until the agent has read the relevant JSON,
extracted the decision/status data, and translated it into an operator-facing
judgment. Do not respond with only paths, commands, report links, or raw status
output; use those as evidence links after the verdict, evidence quality,
effective grader coverage, risks, and next action.

For the typed agent/web run path, the request operation timeout is a
no-progress window, not a total runtime limit. Typed progress renews the
persisted window across interruption and resume, while an unchanged run still
fails closed and an absolute 12-hour backstop fences work that never reaches a
canonical result. Renewal does not itself authorize extra model execution;
the existing recovery policy remains authoritative. A local or cloud executor
adapter may drive the same typed request, but the customer projection remains
the three fields above.

The signed-in hosted shell at `https://www.stet.sh/app` connects GitHub through
Clerk before it can list repositories. GitHub's OAuth `repo` scope is broad and
must be approved by the customer; connection alone does not authorize a Stet
run. The customer then selects one repository, and the server revalidates that
exact repository before persisting the benchmark request.
If a public repository is outside the account's GitHub affiliations, the
customer may find it by exact `owner/name`; the connected GitHub token resolves
its provider ID, and the same server-side revalidation still gates the grant.

The hosted run ID is a durable reconnect handle. While its projection is
`working` or `recovering`, show progress only; while it is `needs_action`, show
the exact typed action without report findings. A completed run may separate
directional evidence from protected confirmation only after the canonical
Trial Result is verified. Missing or mismatched report bytes fail closed to
`review_result` rather than reusing an earlier finding.

A hosted quality-and-cost result also requires fresh, native decision-grade
cost evidence. Missing, stale, or directional cost evidence remains available
for exact artifact inspection but surfaces as `needs_action / unavailable /
resolve_blocker`; never present it as a completed cost claim.

If bounded automatic recovery ends before producing a canonical Trial Result,
the terminal action identifies the result-authority owner and says to rerun
only after that authority is repaired. Do not replace it with generic blocker
text or infer report findings from the failed attempt.

If evaluation preflight refuses the run before launch, preserve its typed
`eval_plan_blocked` action: the Evaluation owner resolves the plan blocker and
reruns the evaluation. Never infer report findings from this terminal.

When the Trial Result has no valid native or adaptive behavioral lane, surface
`needs_action / unavailable / review_result` and preserve its typed timeout,
non-start, or unknown-evidence action. Do not turn that report's internal hold
into `keep_current`. Valid native/adaptive disagreement remains an explicit
`complete / inspect / review_result` conflict.

Render `decision_receipt.why` and `decision_receipt.next_action` as canonical
report interpretation, separate from the typed customer `action`. A fixed
diagnostic may prove the hosted submit, reconnect, and report join, but it does
not prove grader or model quality; say that limitation explicitly in the
canonical interpretation and never promote it into protected confirmation.

When an eval receipt carries an `interpretation` block (on `eval_rules_plan.v1.json`
with `kind: preview`, or `eval_report.v1.json` with `kind: performance`), base the
user-facing read on it: state every `must_convey` point in your own words, never make
any `must_not_claim` claim, lead with the performance/quality `points` (per-dimension
and per-lane win/draw/loss tallies), and surface `next_action`. For a performance
brief, the `must_convey` list fixes a calibrated register: state the result as plain
odds from `confidence.odds_favor` (e.g. "19-in-20", "4-in-5", "even-odds") — never as
a decimal probability or the word "superiority" — use the verb that matches
`confidence.tier` (`strong` → "Ship it" / "Promote"; `likely` → "Ship and watch [X]"
/ "Confirm first"; `flat` → "Don't ship on this alone"), and order your relay as
evidence and odds, then the verb, then what to watch. Offer the `one_liner` field
verbatim if the user needs to justify the decision, and mention `track_record` when it
is populated. Never relay a bare posture/verdict token (e.g. "it says inspect_only")
as if it were the result; `inspect_only` is the expected posture for an exploratory
probe, not a failure or a sign Stet is useless.

If the persisted `eval_report.v1.json` for the flow already exists, reuse it.
Ordinary output roots commonly persist it at
`<root>/.stet/eval-report/eval_report.v1.json`; change-manifest rules flows
persist it next to the resolved rules runtime under `.stet/eval-rules/...`.
When the locator is unclear, use the matching `stet eval report --out ... --json`
or `stet eval report --change-manifest ... --json` command to locate or
materialize it. Read `decision_receipt` for recommendation, confidence, readiness,
grader coverage, and next action (the verdict string lives on
`decision_receipt.recommendation`; the top-level `lifecycle.decision`
sibling mirrors it). Read top-level `trial_context` for task
corpus, task selection, Harness Surface, Search Space, baseline/candidate,
supporting evidence, freshness, and raw machine recommendation refs.
When present, `evidence_quality.readiness_state` and
`claim_readiness.claims[].readiness_state` are compact machine-readable reasons
for readiness such as `decision_grade`, `directional`, `abstained`,
`insufficient_evidence`, or `needs_review`. They explain evidence posture or
claim status; they do not replace `decision_receipt.recommendation`,
`evidence_quality.posture`, or claim `status` as the action gate.

Authority tiers:
- `eval_report.v1.json`: first read for completed optimizer Trial Results
- `stet eval status --json`: first read for active liveness and blockers
- `experiment.json`: compare evidence authority for diagnosis
- `release.v1.json`: lifecycle authority for release and monitoring diagnosis
- `task_decision.json`: task-level scoring authority
- `task_detail.json`, `trajectory.json`, logs: inspectability and debugging

Do not reconstruct a verdict from `experiment.json`, `summary.json`, pass-rate
heuristics, or task files unless you are explicitly inspecting supporting
evidence or handling an old root without a persisted Trial Result.

If status and persisted evidence disagree, do not stop at the first payload.
Follow `evidence_refs`, the rules runtime, and any persisted
`eval_report.v1.json` / compare report, then explain the contradiction and fail
closed to inspect when the evidence remains degraded.

After the operator-facing judgment, use post-run learning when the user is
debugging, improving, or optimizing behavior. Prefer subagents when available:
one can inspect representative trajectories, one can check evidence validity
and grader/provenance gaps, and one can synthesize candidate improvements
within the current Search Space. Subagent findings are diagnosis, not graders;
summarize them as causes, artifacts, one recommended next lever, and the
evidence that would confirm or refute that lever on the next run. Skip this
extra QA for healthy active runs unless the operator asks for diagnosis.

## Core Agent Loop

```
user question
     │
     ▼
identify Search Space + route (SKILL.md)
     │
     ▼
execute or resume Trial (`stet` command)
     │
     ▼
read status or Trial Result JSON
     │
     ▼
terminal receipt (human projection)
     │
     ▼
recommended next step
     │
     └──► next command ──► terminal receipt ──► ...
```

## Receipt Format

Always:
- Answer the user's actual question first: `safe`, `not safe`, or `inconclusive`
- Include `confidence: high|medium|low`
- Name the current pipeline step
- Show a tiny data view (delta, count, bar) so the user sees what changed
- Explain why the recommended next action is next
- End with one recommended next step, including the exact command when there is
  a concrete command to run

Use compact instrument-style ASCII receipts. Prefer plain aligned lines over
heavy box borders.

### Finished Receipt

```text
STET :: <FLOW NAME>

answer      <safe | not safe | inconclusive>
confidence  <high | medium | low>
step        <current> -> <next>
compare     <what vs what>
sample      <N tasks>
delta       <dimension deltas>
driver      <dominant reason>
evidence    <path to root>
why         <why the recommended action is next>
recommend   <one next step>
command     <exact command, if applicable>
other       <material alternatives, if useful>
```

### Running Receipt

```text
STET :: STATUS

step        <current step>
state       <active | waiting_on_model | waiting_on_evaluator | no_progress>
health      <active | stalled>
progress    <N/M tasks>
idle        <time since last artifact>
evidence    <path>
why         <why wait/inspect/stop>
recommend   <wait | inspect | stop>
command     <exact status or inspect command, if applicable>
other       <material alternatives, if useful>
```

### Receipt Rules

- ASCII only, instrument-grade: measured, aligned, signal-first
- Minimum rows: `answer`, `confidence`, `step/state`, data/compare, `driver`,
  `evidence`, `why`, `recommend`
- The recommended next step is a real action the agent can take with normal
  tools, not a synthetic menu item.
- Include `command` only when the next step is a command. For edits, state the
  target file and hypothesis instead of inventing a command.
- If no real result exists yet, skip the terminal receipt but still name the
  next useful command or wait/inspect step.
- `STET_STATUS_SUMMARY ...` stderr lines are operator-facing mirrors of status,
  not the primary automation contract. For automation, read
  `stet eval status --json`.

### Per-Flow Data Minimums

- Quick probe / config diff: comparator, sample size, pass/equiv/review delta,
  dominant driver
- Smoke / full eval: verdict, confidence, leading model/arm, main
  differentiator, main risk
- Compare: baseline, candidate, delta, decisive dimension, confidence
- Artifact loop: weakest dimension, best/latest delta, target threshold,
  evidence hook
- Release / monitor: trust state, rollout state, freshness, rerun delta

## Next-Step Recommendations

Name exactly one next step unless the user asks for options. When the operator
has already asked for an eval, repair, resume, optimization, or iteration loop,
execute the next step by default if it is inside the approved Search Space,
preserves evidence, does not mutate lifecycle/release state, and does not exceed
the approved spend posture. Stop and ask only when the next step crosses a stop
rule. Use ordinary verbs the agent can act on: `inspect`, `repair`, `rerun`,
`revise`, `wait`, `baseline`, `promote`, `rollback`, or `stop`.

For command-backed steps, include the exact command. For edit-backed steps,
name the file, the one-lever hypothesis, and the rerun command that will test
it. If the edit will be delegated, name the subagent experiment handoff, but
keep the receipt's verdict grounded in canonical Stet artifacts. For stateful
release steps, name the release artifact or change manifest that the command
will mutate.

Receipts should make the continuation state explicit:

```text
action_taken   inspected the two regressed tasks and weakest-dimension deltas
lever          skill instruction / report-reading obligation
hypothesis     agents skipped decision_receipt because the skill over-emphasized
               summary output before the canonical Trial Result
test           move the Trial Result read obligation earlier and rerun the lane
result         pending
implication    if receipt obligations recover, continue to checkpoint; if the
               same miss repeats, pivot to grader/report design
check          pending; result will decide whether this lever class is viable
next           revise the skill text once and rerun the same lane
stop_if        new spend, changed Search Space, lifecycle mutation,
               destructive repair, auth blocker, or invalid/inspect-posture
               evidence
```

When the operator asks for history ("how did we get here?", "what did we try?",
or "why is this next?"), answer from the loop ledger and canonical artifacts
first. If the history exists only in chat, automation text, or memory,
reconstruct it best-effort, say the ledger was missing, and write the compact
history before spending or launching another candidate. Include the rejected
lever classes and the contradiction check that justifies the next move.

Alternatives are allowed when they change the operator's real choice, but keep
them prose-first:

```text
recommend   repair grader coverage
command     stet eval rules repair --change-manifest .stet/rules/stet.change.yaml --json
other       inspect task evidence before repairing; stop with current inspect verdict
```

## Error Handling

When a `stet` command fails, do not blindly retry. Report and diagnose. If
status/report emits a deterministic recovery command that preserves evidence,
run it automatically when the operator has already asked for evaluation,
repair, resume, or improvement. Do not auto-retry auth failures, destructive
restarts, lifecycle mutations, or commands that discard evidence.

| Error pattern | Agent action |
|---|---|
| Command not found / CLI error | Check `stet` installed and on PATH. Report. |
| Auth failure / 401 / 403 / entitlement denied | Report credential or license issue. Do not retry. |
| `entitlement_verification_unreachable` (exit 22) | Not a license denial. Stet already retried the entitlement check with backoff and the control plane stayed unreachable. Report the connectivity fault, not billing; rerun only after connectivity is restored. |
| `waiting_on_quota` | Wait until `retry_after`; Stet will resume automatically and reuse completed artifacts. |
| Timeout | Read `stet eval status --out <root>` first. Recommend wait when healthy, rerun only after a real stall or explicit discard. |
| Docker / container failure | Run `stet harbor cleanup` first. If no run is active, offer `stet harbor cleanup --apply`; add `--prune-buildkit` only for explicit BuildKit cache cleanup. Then rerun with lower effective concurrency. |
| Partial / incomplete compare | Read `compare_state.next_action`. Run deterministic evidence-preserving recovery when already authorized; otherwise ask. |
| Invalid or degraded evidence | Read `validity` / `evidence_quality`. Lower confidence, explain the degradation, and fail closed to inspect when needed. |
| Empty / zero-score grading | Check grader cmd. Recommend rerun only after fixing the grader path/config; otherwise inspect. |
| `HOLD` / `INSPECT` state | Valid terminal states, not errors. Recommend the evidence inspection that resolves the uncertainty. |

### Error Receipt

```text
STET :: ERROR

step        <flow that failed>
error       <one-line summary>
evidence    <root or log path>
why         <diagnosis and what to try>
recommend   inspect error evidence
command     <exact inspect/status command, if applicable>
other       rerun only after fixing the input; stop with current state
```
