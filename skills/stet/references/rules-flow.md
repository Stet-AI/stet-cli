# Rules Flow

Inherits [operator-contract](operator-contract.md) for receipt format and
next-step recommendations.

```
context/reuse check -> manifest resolve -> eval rules plan -> eval rules -> status -> report
                                                               |          |
                                                            wait     promote / inspect / stop
                                                               |
                                                         repair compare
```

Use this for manifest-backed change control.

This is the right path when the operator wants a formal rollout decision from
`stet.change.yaml` and `stet.suite.yaml`, not just a repo-local directional
read.

For AGENTS.md, CLAUDE.md, shared skill, or harness-policy optimization, this is
also the required path for any candidate the agent intends to keep, recommend,
baseline, promote, or describe as improving shared behavior. A prior
`config-diff` can be cited only as a directional prefilter; it does not replace
the rules run or prove custom `agents_*` grader coverage.

Route within rules:

| Need | Stay or jump |
|---|---|
| Ordinary rollout manifest | Stay here. |
| AGENTS.md / CLAUDE.md manifest examples and overlay details | Stay here; see "A/B Testing AGENTS.md or CLAUDE.md". |
| Shared skill A/B, revision, or wrapper run | Jump to [rules-skill-loop](rules-skill-loop.md). |
| Active status or stuckness | Jump to [status-checkin](status-checkin.md). |
| Incomplete compare recovery | Stay here for `eval rules repair`; use [status-checkin](status-checkin.md) for active health. |
| Baseline freshness and reuse | Stay here for rules-specific freshness; keep root baseline rules in mind. |

## Flow

```bash
stet manifest resolve --change-manifest .stet/rules/stet.change.yaml
stet eval rules plan --change-manifest .stet/rules/stet.change.yaml --suite-manifest .stet/rules/stet.suite.yaml --json
stet eval rules --change-manifest .stet/rules/stet.change.yaml --suite-manifest .stet/rules/stet.suite.yaml
stet eval status --change-manifest .stet/rules/stet.change.yaml --json
stet eval rules repair --change-manifest .stet/rules/stet.change.yaml --json
stet eval report --change-manifest .stet/rules/stet.change.yaml --json
```

Roles:
- `context/reuse check`: before any charged launch, run
  `stet context --repo <repo> --json` unless you are already anchored on a
  specific active run or completed report. Prefer an exact frozen baseline from
  context, or freeze a complete eligible baseline arm/root, when it preserves the
  task slice, Harness Surface, Search Space, grader coverage, and validity. A
  partial baseline arm is not reusable until it has required arm artifacts such
  as `manifest.json` plus `reports/summary.json`; a completed baseline from a
  different slice is not a matched baseline. When repo context cannot be
  assembled, `--json` emits a structured `error` envelope on stdout and keeps a
  non-zero exit; use `error.code` and `error.action` to choose the next setup
  step.
- `manifest resolve`: inspect normalized inputs before launch. Prints the canonical resolved change manifest as YAML (or JSON with `--json`); injected defaults (e.g. `context.baseline.source`, `context.candidate.source`, `policy.version`, `treatments[*].path`) are inlined silently — there is no separate validation verdict. On a malformed manifest, `manifest resolve` exits non-zero; without `--json` it emits a plain-text stderr line, and with `--json` it emits a structured `{"error": {"code", "message", "field"}}` envelope on stdout. A non-zero exit is the validation contract — treat it as "malformed manifest" and read `error.code` / `error.field` (or the stderr line) for the field-precise reason.
- `eval rules plan`: preflight tasks, arms, graders, frozen-baseline reuse, cost confidence, missing pricing/cost data, and cheaper alternatives without launching compare evidence. It persists an `eval_rules_plan.v1.json` receipt with replay-validity identity that a matching launch can reuse. Before replay, plan resolves every charged arm through the same local provider/config boundary as execution; `launch_error.phase: resolve_arm_model` means the model cannot launch, so use a registry-backed key for CLI `--baseline-model` / `--candidate-model`, configure its provider, or pass `--ai-cmd` for a custom provider. Keep `model:<name or alias>` selector syntax inside YAML manifests; do not pass that selector wrapper literally as a CLI model value. Before launch, require every verifier stdout/stderr path named by replay validity to remain readable after plan cleanup; a missing path is a fail-closed artifact-lifecycle blocker, not reusable gold proof. It is not free: plan runs the Harbor `oracle`-agent gold-replay validation containers to populate `replay_validity` and runs the LLM-grader preflight, so under contention it routinely takes 8–10+ minutes; replay tasks run through a bounded concurrent pool, and `--harbor-concurrency` raises that pool (effective replay parallelism is capped at 4). Replay validity uses matching proven dynamic F2P selector evidence from `build_logs/test_selection.json` when available, then `task.yaml` `validation.fail_to_pass_tests`, before falling back to broader `tests/test_outputs.py` commands. A future `--quick-plan` that skips replay validation does not exist yet; when an operator needs a sub-minute readiness check, reach for `stet manifest resolve` instead. The next command, `stet eval rules` without `--plan`, is the charged launch. The plan output's `task_selection_adequacy.verdict` is usually informational; values such as `insufficient_history` describe historical sample size for confidence calibration. Exception: AGENTS.md/CLAUDE.md rules runs below 10 selected retained tasks are blocked as `task_selection`; expand the onboarding dataset first instead of launching a tiny rules comparison. The plan receipt also carries an `interpretation` (`kind: preview`) block; narrate it to the user per the operator-contract interpretation rule — state the odds and tier-matched verb from `confidence`, offer `one_liner` verbatim, and never relay raw posture tokens.

  If every replay verifier is blocked by a typed Harbor runtime failure (for example, an unavailable Docker daemon, auth, quota, or rate limit), `replay_validity.status` is `unchecked`, not `replay_slice_invalid`. A recognized pre-test dependency-fetch failure receives one confirmation retry; if it remains blocked, it is likewise `unchecked`. An operator interrupt (context cancellation) also leaves unreached tasks `unchecked` instead of convicting the slice. Preserve the per-task receipts, restore the Docker or registry/proxy prerequisite, and rerun the same plan; do not drop or replace tasks on that evidence.
- `eval rules`: launch the bounded rules-backed run. By default the compare projects Harbor test outcomes. Pass `--retest-tests` (or equivalently `--validate-arg "--retest-tests"`) on the main `stet eval rules` launch to run real validate-side tests on both arms instead of projecting; it applies symmetrically to baseline and candidate. The setting is persisted in the rules runtime artifact and re-applied automatically by `--relaunch-arm`, so a relaunch retests the same way the original launch did. Retest is opt-in only on the main launch (not the `checkpoint`/`holdout`/`skill` subcommands). When the fresh compare writes incomplete required grader coverage, launch makes one bounded in-place repair/regrade attempt before final reporting; use `eval rules repair` if coverage remains incomplete or the run is interrupted.
- `eval status`: explain the current phase or health
- `eval rules repair`: recover/rebuild report and grader coverage from the persisted runtime without running a model-under-test agent. A `patch_repair_required` blocker means a non-empty `agent.patch` lacks validation; run the emitted `stet runs repair-patches --out <arm-root>` command. Patch repair first runs functional verifier retests with no model or evaluator invocation, then separately backfills AI coverage and requested graders; unavailable evaluator capacity leaves a retryable quality receipt without discarding the verifier result. `--revalidate-tests-only` rejects `--discover` and `--ai-cmd`; it uses only the retained patch. Only explicit `--relaunch-arm <arm>` can spend tokens, and only for selected transient empty-patch cells. `eval rules resume` remains accepted for compatibility. Pass `--parse-retries N` to forward grader JSON parse-repair attempts during regrade recovery. Pass `--report-mode separate_axes|strict_publishable_pass` to pin the reporting mode when the baseline and candidate arms were produced by Stet binaries whose default drifted; baseline mode is used automatically otherwise.
- `grader_profile_mismatch`: repair/regrade blockers include expected and actual evaluator runtime, provider, command hash, and measuring-device digests so operators can distinguish real profile drift from reconstruction bugs.
- `eval report`: read the finished rollout decision. Default reporting uses
  exact F2P task-validity evidence. When the operator is claiming independent
  regression coverage or authorizing a broad rollout, add
  `--p2p-policy required_for_regression_claim`; every realized task must then
  prove an independently isolated test passes at both base and gold. Missing,
  ambiguous, unsafe, or failed P2P evidence makes the report `inspect` rather
  than invalidating F2P task admission. An intentional exception uses the
  existing explicit `stet promote --allow-inspect --reason "..."` override.

`eval status --change-manifest --json` reports three axes. `rules_runtime`
means metadata is `resolved`, `unresolved`, or `stale`; `arm_evidence` means
compare arm artifacts are `none`, `partial`, `running`, `complete`, or `failed`;
`compare_decision` means the decision is `reportable`, `missing_experiment`,
`inconsistent`, `active`, or `blocked_until_report`. `active` means the arms are
still running, so the report is legitimately not materialized yet — keep polling
rather than repairing. If arm evidence exists but
`experiment.json` is missing, the decision remains inspect-only. Repair with
`stet eval rules repair --change-manifest ... --json` when the launch exited or
stalled; use `--restart` only to discard evidence.

The same JSON also carries `phase_tree` plus
`trial_result_reportability`: `active_but_healthy`, `partial_artifacts_only`,
`ready_to_report`, `blocked_until_report`, or `final_report_available`.
Use `trial_result_reportability`, not `compare_decision`, as the heartbeat
authority for active/partial/ready/final Trial Result status.
Treat smoke summaries, trajectories, task details, and arm summaries as
liveness/partial evidence until reportability reaches `ready_to_report` or
`final_report_available`; do not infer keep/reject from those partial artifacts.

In `eval report --json`, `evidence_quality.factors[].signal=="compare_state"`
means the compare artifacts reached a coherent terminal state. Missing grader
coverage is reported separately as `grader_coverage`, and may still keep the
report inspect-only.

The envelope also carries a top-level `activity_state` of `running`, `stalled`,
or `exited` so a polled receipt can disambiguate "no evidence yet because still
running" from "no evidence yet because the run died." `activity_state` is
authoritative: an embedded `report.execution.status` of `inspect` is provisional
unless `activity_state == "exited"`. While `activity_state` is `running` or
`stalled`, treat any embedded `report` as in-flight scaffolding rather than a
terminal verdict, and re-poll instead of acting on it. Note that this top-level
field is distinct from the per-arm `run_status.activity_state` (values
`active`/`waiting_on_*`/`no_progress`), which describes one resolved arm's
internal phase rather than the launcher process as a whole.

When the agent harness records an exception on any per-task run (e.g. codex
crashing during `agent_setup`), `eval status` surfaces the most recent failure
in a top-level `last_error` field with `type`, `message`, `agent`, `task_id`,
`phase`, and `occurred_at`. The text renderer prints a `Last error:` line. Use
this to tell whether the agent itself or the Stet wiring is broken before
chasing downstream grader errors. The field is omitted on happy-path receipts.

Pre-arm launcher failures (baseline/candidate context resolution, skills-root
staging, grader preflight, harness resolve, frozen-baseline load, rev-range buildability, task selection) are
surfaced separately as a top-level `launch_error` field on the
`eval_rules_runtime.v1.json` artifact, on `eval status --change-manifest --json`
when launch is blocked, and on `eval report --change-manifest --json`
(where `decision.reasons` and `decision.next_action` are also overridden so
the receipt names the launch failure). The skill wrapper preflight
(`eval rules skill --plan --json`) emits the same struct via the
`evalRulesSkillPreflightFailureV1` envelope on stdout. The shape is
`{phase, message, target, code, remediation, occurred_at}`; `phase` is one of
`resolve_baseline_context`, `resolve_candidate_context`, `stage_skills_root`,
`grader_preflight`, `harness_resolve`, `frozen_baseline_load`,
`rev_range_buildability`, or `task_selection`.
`launch_error` and `last_error` can coexist when the launcher fails after a
partial runtime already saw per-task crashes. Read `launch_error` first when
`stet eval rules` exits before any per-task arm runs; the per-task agent
crash path is `last_error`.

For AGENTS.md/CLAUDE.md onboarding, `code=instruction_dataset_incomplete`
means the suite points at task directories without a dataset
`build-summary.json` clean-build marker. Do not interpret the directory count
as retained evidence. Rerun `stet suite build --restart`, or build to a fresh
`--out`; then update the suite only after `eval.dataset` points at the
completed dataset root.

The `code` field disambiguates structurally similar phases. Within
`resolve_baseline_context` / `resolve_candidate_context` you may see:

- `code=context_path_unresolved` — the requested AGENTS.md / CLAUDE.md /
  docs path does not exist at the configured baseline ref. Remediation
  points at the manifest path or the `context.baseline` pin.
- `code=default_branch_unresolved` — the repo's default branch could not
  be resolved (origin/HEAD not set, HEAD detached, or the same-named
  remote ref missing). `target=default_branch`. Remediation names the
  git-config fix (`git remote set-head origin -a`) or the
  `context.baseline.source` pin. Common in worktrees and freshly-cloned
  repos where origin/HEAD has not been set.
- `code=repo_not_a_git_repository` — the configured `repo:` path does
  not point at a git working tree. `target=repo`. Almost always a
  manifest-authoring bug: relative `repo:` values in `stet.suite.yaml`
  are resolved against the **`.stet` ancestor's parent (the repo root)**,
  not against the suite file's own directory. For a suite that lives at
  `<repo>/.stet/<somewhere>/stet.suite.yaml`, the canonical form is
  `repo: .`; writing `repo: ../../..` over-traverses out of the repo.
  Remediation points at the `repo:` field of the suite manifest.

Within `grader_preflight`, `target=grader_ai_cmd` and you may see
`code=grader_preflight_failed` for an unavailable or invalid evaluator command,
or `code=grader_ai_session_limited` when the evaluator reports quota, rate
limit, or session-limit exhaustion. Remediation points to waiting for reset or
choosing an available grader AI command/model, then rerunning `stet eval rules`.

Within `task_selection`, AGENTS.md/CLAUDE.md runs may emit
`code=instruction_dataset_too_small` when the retained dataset has fewer than
10 qualifying tasks. Qualifying means `proven_dynamic_f2p` selector proof
(`repo_tests_only` and tasks with no qualifying selector evidence are
excluded, fail-closed), then deduped by exact source commit so one PR cannot
be double-counted. Multiple independently replayable commits in the same
package remain distinct tasks; package concentration is a signal to inspect in
task-selection evidence, not a reason to block launch. Follow the remediation:
expand or rebuild the onboarding dataset
with an onboarding-scale discover command such as
`stet suite discover --repo . --rev-range HEAD~200..HEAD --limit 200 --target-pass 25`,
keep quality lanes on, then rerun `stet eval rules` with a larger retained
slice that carries real F2P selector proof.

Do not treat that floor as a reason to switch to one-task `probe --file` or
`config-diff`. AGENTS.md/CLAUDE.md probe and config-diff reads use the same
onboarding floor: under 10 retained ready tasks is setup-incomplete, not an
instruction-surface signal.

`--ai-cmd` is a launch-only override for `stet eval rules` and, for worktree
arms, is also the trusted shell command run as the coding agent (`/bin/sh -c`).
Use an absolute script path when launching from scratch directories. The
default evaluator and
LLM-backed graders resolve from `ai.default_provider` (or an auto-discovered
provider) and authenticate off that provider's local credential — for Claude,
stet's long-lived `setup-token` — so no wrapper command is needed; pass
`--ai-cmd` only to override the provider. `eval.grader_ai_model_id`
in `stet.suite.yaml` supplies the independent evaluator for LLM-backed graders
so the model under test does not grade its own work. Stet defaults to
provider-native schema output through the matching local CLI; set
`eval.grader_runtime: shell_text` with `eval.grader_ai_cmd` only when forcing
the legacy shell-text evaluator. `--grader-ai-model-id` is the matching CLI
override, and `plan` / charged launch refuse pre-flight when neither the suite
nor the CLI supplies an evaluator and the resolved grader set includes any
LLM-backed grader.

For agentic v2.alpha pointwise grading, set
`eval.grader_runtime: v2.alpha_rewardkit` or pass
`--grader-runtime v2.alpha_rewardkit`, and still provide
`eval.grader_ai_model_id` / `--grader-ai-model-id`. Stet rewrites the existing
candidate-blind `verification_contract.v1` for the legacy RewardKit path. On
source-pack-bound regrade synthesis, Stet instead has the native agent author
and independently criticize a holistic `AgenticRubricV2`; there is no fixed
criterion-count target. Criteria are task- and repository-shaped engineering
decisions, while reporting dimensions remain tags rather than quotas.
Calibration outcomes establish actual model separation and ceiling headroom;
rubric generation alone does not.
For Codex synthesis, the contract cache sidecar binds the mint's actual model
invocations and token usage; a cache hit makes no new call, and dollar cost is
unavailable when the provider does not report it. If deterministic validation
exhausts the bounded synthesis attempts, the task validation directory retains
a raw-free failure receipt with the same usage, typed failure, and response
hash/byte identity; no contract is published.
Stet then runs one read-only agentic judge session per task/arm, with bounded
retries only for malformed response shapes. The direct candidate grader returns
one judgment for each original rubric criterion: `bar_met`, optional
`headroom_met`, evidence citations, concise reasoning, and a typed abstention
when the available evidence cannot support a trustworthy answer. It does not
translate holistic criteria into `.__bar` / `.__headroom` pseudo-criteria or ask
the model to echo conjunct text. RewardKit retains a diagnostic projection of
the completed judgment rather than becoming a second semantic language.
If that bounded response-shape retry budget is exhausted, the task remains
unavailable with `failure_kind=evaluator_runtime` and
`failure_category=runtime`; contract validation continues to fail closed as
`config` / `config` before judge invocation.
The judge sees only `{repo/, agent.patch,
verification_contract.v1.json}` and every yes/no verdict requires a valid
candidate-evidence line citation from `repo/` or `agent.patch`; a contract
citation may only supplement it. Stet also re-derives the staged contract's
bindings from the current task instruction, gold/test patches, base snapshot,
F2P/P2P names, and instruction surfaces; stale or cross-task contracts fail
closed. Tasks missing a staged `verification_contract.v1` fail closed as
unavailable; on `stet runs regrade-graders`, add
`--synthesize-verification-contracts` to synthesize missing candidate-blind
contracts (cached by task identity, so every arm of the same task reuses one
identical contract). Synthesis accepts Claude, Codex, or explicit `cursor/`
models via `--ai-model-id` and uses the provider-specific isolated transport:
Claude uses its zero-tool Claude session, Codex uses native Codex CLI execution
with isolated configuration and read-only sandboxing, and explicit `cursor/`
models use the Cursor `agent` CLI in read-only ask mode confined to the
workbench, with the synthesis prompt written to a file under the isolated
runtime temp directory rather than passed as a huge positional argv. Default `--parse-retries 1` permits one semantic
repair after the initial synthesis response, while transport failures do not
retry. Add `--force-fresh-verification-contract` with
`--synthesize-verification-contracts` to quarantine and rebuild an otherwise
valid staged/cache contract; invalid regular confined staged/cache entries are
also quarantined before rebuild, while unsafe paths still fail closed. Use
`--verification-contract-cache-dir <dir>` to bind cache authority to an
isolated run root instead of the default user cache. `--seeds` must remain `1`; after an exit-0 invocation, only a
deterministically malformed **judge** response shape may be retried within
`--parse-retries`; runner, timeout, invalid usage telemetry, citation/evidence,
and scoring failures are terminal. It cannot be combined with `eval.grader_ai_cmd`,
`--grader-ai-cmd`, `--grader-provider`, or a silent v1 fallback. Docker and
worktree backends are supported, but worktree evidence must carry current
decision-grade integrity for the selected task/base commit.

The alpha trace records actual judge invocations and usage. Claude records its
reported cost, wall/API duration, and turn count. Native Codex records required
token usage and reports cost as unavailable when the CLI does not provide it;
missing or inconsistent usage is terminal. Error envelopes and malformed output
after the bounded structural retry budget also fail closed without further calls.
`--provider-cost-cap-usd <amount>` is a stricter pre-invocation gate than
`--call-budget`: it requires a provider-issued, non-overridable all-in USD
reservation covering synthesis, judging, repairs, retries, and overhead. When
the selected provider exposes no such bound authority or USD observability, the
ordinary command emits `provider_cost_admission.v1` with zero invocations and
stops; a call count or token estimate never satisfies this gate.
When native Codex exits before a usable grade, the unavailable trace retains
only the exit code, stdout/stderr SHA-256 and byte counts, a fixed failure
class, any observed fixed terminal event type, and whether a provider response
was observed. If the failed process emitted one internally consistent completed
usage event, the trace also retains its token counts and reported cost status;
otherwise usage remains unavailable. It never persists raw command output.

The direct alpha judge supports confined Claude, Codex, and Cursor profiles on
the prepared candidate-blind workspace. Claude receives only `Read`, `Grep`,
and `Glob` under `sandbox-exec` on macOS or `bwrap` on Linux. Codex runs direct
`codex exec` with an isolated home, native read-only sandbox, read/search shell,
and no native delegation or web extensions. Cursor runs `agent` in isolated,
sandboxed ask mode. Each profile binds its executable, confinement identity,
and agent topology.

Pass `--grader-subagent-max N` with `v2.alpha_rewardkit` to compare a
zero-subagent judge against exactly N separately confined Stet evidence scouts
plus one final judge. Scouts receive deterministic criterion partitions; the
final judge receives their structured findings but must still independently
return the complete criterion set with valid candidate citations. Budget at
least `N+1` calls per task, plus any configured final-response shape retries.

For a same-model AGENTS.md A/B, v2 keeps one candidate-blind verification
contract fixed across both arms and measures the code artifacts induced by the
two instruction files. Each arm binds the exact AGENTS.md path,
present/deleted state, content SHA-256, and shared treatment digest. The result
may become decision-grade only when `grader_discrimination.v1.json` certifies
the exact v2 profile for the `same_model` / `instruction_surface` /
`agents_md` boundary. A cross-model certificate, non-v2 grader, unchanged or
incomplete AGENTS.md identity, or compound treatment remains inspect-only.

For Cursor-backed model-under-test runs, use `Composer 2.5` / `composer-2.5`
and `agent.name: cursor`; do not use `composer-2.5-fast` unless the fast tier is
the explicit treatment. Keep graders independent with `--grader-ai-model-id`;
add `--grader-ai-cmd` only for legacy shell-text grading. A local `agent login`
session is enough; Stet bridges the host Cursor OAuth credential into Harbor
without requiring `CURSOR_API_KEY`.

If a Cursor-backed run records a zero-byte selected patch with
`agent_setup_failed`, `agent_bootstrap_failure`, or
`verifier_failed_before_patch_application`, the agent did not produce valid work.
Treat the run as a harness/bootstrap failure: fix Cursor auth/config or the
pre-patch verifier boundary and rerun, instead of regrading or interpreting
zero-pass metrics as model quality.

Cursor is not a `provider_schema` grader runtime. Route it explicitly through
`v2.alpha_rewardkit` with a `cursor/<model>` judge id so Stet owns the isolated
ask-mode command, strict result parsing, citations, profile identity, and call
accounting instead of relying on a shell-text wrapper.

For Claude model-update selectors, `model:opus 4.8` is accepted as an alias for
canonical `claude-opus-4-8`. Cost estimates use the bundled pricing table in
`internal/h2h/pricing.v1.json`; if that metadata is missing for a future model,
the plan/report cost surface must say so instead of implying priced evidence.

To iterate on a high-signal slice from an existing dataset, pass repeatable
`--task-id <id>` to `eval rules plan` and `eval rules`, or put the stable slice
in the suite manifest as `selection.task_ids`. Task IDs must match ready task
directories in `eval.dataset`.

When you need Stet to find N launchable tasks instead of hand-picking
replacements, run `stet suite select --suite-manifest <stet.suite.yaml>
--target-valid N --out <dir>` first. It treats suite candidates as historically
merged / selected until gold replay proves them valid, writes a yield receipt,
and emits a derived suite manifest whose `selection.task_ids` are gold replay
valid / launchable.

For `agents_md` / `claude_md` change manifests, `suite select` also enforces
the 10-task instruction-surface floor before it prints a plan command. If the
receipt reports `instruction_dataset_too_small`, follow `next_actions` to
expand and rebuild the retained slice; do not run `eval rules plan` from that
underfloor suite.

For a predeclared, fixed directional study only, an operator may record
`change.rules.instruction_dataset_policy:
operator_authorized_retain_proof_qualified`. This retains duplicate
source-commit entries only when all ten selected tasks still carry
`proven_dynamic_f2p` proof; it does not lower the floor or waive missing
proof. The plan and runtime receipts expose the exception, and the resulting
instruction-surface evidence remains non-independent.

For optimization loops, add `--plan-task-slices --iteration-count N
--checkpoint-count N --holdout-count N --seed <seed> --change-manifest
<stet.change.yaml>`. This writes `iteration.suite.yaml`,
`checkpoint.suite.yaml`, `holdout.suite.yaml`, and `task_slice_plan.v1.json`,
then wires the suites into `change.rules`. `checkpoint` is the validation lane;
there is no separate public `screening` lane. The planner receipt explains
selection strategy, fallback signals, exclusions, and holdout contamination, but
it does not replace replay-validity checks.

##### Build-proof reuse at selection (STET-622)

In a one-build → immediate-slice flow, `suite select` and a fresh dataset build
prove an overlapping fact (gold-pass). By default, when a candidate's
`build_logs/test_selection.json` carries a proven-dynamic-F2P proof whose
recorded task + environment identity still matches the task on disk, `suite
select` reuses that proof as the selection eligibility signal and **skips the
gold replay** for that candidate. This mirrors the STET-375 freshness-gate
shape: build records an identity (`build_identity` block: environment-group id +
task content hashes) at proof time, and selection recomputes + compares it at
use time.

- The skip is **freshness-gated, never blind**: if the recorded identity does
  not match (task content drift, env-group change, missing identity on a
  pre-STET-622 build), `suite select` falls back to a real gold replay. No
  candidate is ever selected on stale evidence.
- Each attempt in `suite_selection_receipt.v1.json` records
  `validation_source`: `reused_build_evidence` (proof reused, replay skipped) or
  `gold_replay` (fresh gold test ran). The receipt also carries roll-up
  `reused_build_evidence_count` and `replayed_count`.
- `--force-replay` forces a real gold replay for every candidate regardless of
  evidence freshness — the escape hatch when you want to re-validate the slice.
- Limitation: reuse applies only to `proven_dynamic_f2p` evidence (a recorded
  dynamic base-fail/gold-pass proof). Other proof strengths, legacy v1
  evidence, and pre-STET-622 builds (no `build_identity` block) replay as
  before. Use the same dataset-root path for `stet dataset build` and
  `suite select`; a different spelling (relative vs. absolute, symlinked root)
  leaves the recorded task identity unmatched and the candidate falls back to
  replay — safe, but defeats the optimization.

Put stable variance controls in the suite manifest under `eval:`:
`task_order_seed`, `workers`, `model_workers`, `harbor_concurrency`, and
`harness_cli_cache`. `stet eval rules` accepts matching CLI flags for temporary
overrides; CLI values take precedence over suite YAML. `stet eval rules skill`
also accepts `--task-order-seed` and writes it into its synthesized iteration
suite; omit the flag for fresh per-run randomness.

The harness CLI cache is host-backed, so it needs an environment whose bind
mounts reach your machine: local Docker, `apple-container`, and `singularity`.
Harbor's cloud environments (`--env daytona`, `modal`, `ec2`, …) rewrite every
mount source to its container target, so no host cache can back them. Under
`auto` Stet renders no cache mount there and reports `effective_mode: off` in
`runner_runtime.v1.json`; under `on` it fails the run at launch rather than
report a cache result the host cannot back. Trials then install the agent CLI
from the network unless the verifier image already carries it.

When Stet injects a task dependency-install command, it runs in an ordinary
Dockerfile layer so the resolved Go, Cargo, Node, Python, or other runtime
dependencies persist in the finished verifier image. Stet does not mount a
transient task dependency cache over that destination: a warmed builder cache
alone is not evidence that the finished image can run selected tests offline.

Harbor's Docker backend remains the default. Use `--harbor-backend worktree`
only when the operator explicitly wants local, Docker-free execution from a
local git commit. Keep `repo:` set in `stet.suite.yaml`, pass worktree controls
only as needed (`--worktree-keep`, `--worktree-install=false`,
`--worktree-allow-pre-install`, `--worktree-concurrency N`), and treat
Docker-only controls such as `--harbor-arg` and `--harness-cli-cache` as
unsupported on the worktree path. After each task persists its artifacts, Stet
retires that task's isolated worktrees, object store, homes, and owned build
caches; `--worktree-keep` protects them instead, and the task artifact directory
retains the lifecycle receipt. On worktree, Stet resolves the baseline
default branch from the local branch HEAD only when no `origin` remote is
configured. If `origin` exists but `origin/HEAD` and same-name `origin/<branch>`
are missing, Stet preserves `default_branch` so the strict plan/launch error
surfaces. To pin the baseline explicitly, set
`context.baseline.source: ref` and set `context.baseline.ref` to a commit or
branch in the change manifest. Worktree-backend evidence is inspect-only and
non-decision-grade by default on integrity grounds, so do not make rollout,
model, cost, or efficiency claims from unsandboxed worktree runs. A successful
Docker-free run is expected to read as inspect — it exits with code 21 (not 0)
and a transient `status=failed` line can appear even though the run completed,
so trust the report, not the exit code. Worktree runs also do not emit per-task
trajectory artifacts, so behavior, cost, and token telemetry are unavailable on
this path. Status/report remain the canonical decision readers; use per-task
`worktree_integrity.json` only when diagnosing worktree isolation,
source-mutation, or forbidden-artifact findings.
The integrity scanner recognizes syntactically valid Bazel/Bazelisk target
patterns in parser-proven target positions within direct or simply composed
commands; path-valued flags, redirect operands, post-`--` arguments, and
unsupported shell grammar remain fail-closed.

The Docker-free path also covers dataset build: `stet suite build
--harbor-backend worktree --repo <path>`, `stet dataset regenerate-f2p
--harbor-backend worktree --repo <path>`, and `stet eval rules skill
--harbor-backend worktree` run oracle base-fail/gold-pass verification in
detached git worktrees instead of Docker (`--worktree-keep`,
`--worktree-allow-pre-install`, `--worktree-install=false`,
`--worktree-concurrency N` configure it the same way as on the eval path); for
`eval rules skill`, one flag selection reaches both the internal build and the
delegated `eval rules` launch. `--repo` must be a local git repo containing
every task base commit. Built datasets stay fully portable regardless of
backend, so a later Docker run works unchanged. Worktree-built proofs
(`test_selection.json` `build_identity.runner_backend: worktree`) are not
reused as decision-grade evidence by `eval rules` task selection — a real
replay runs instead — and worktree-built/worktree-evaluated evidence remains
inspect-only for rollout or model claims.

`stet eval rules` accepts `--reasoning-effort low|medium|high|xhigh|max` to set
the reasoning level for both arms (default `high`); it is backend-agnostic and
applies to the worktree path too (e.g. run gpt-5.4 at `medium`). The CLI flag
overrides any `harness_settings.reasoning_effort` declared in the change
manifest. Native Codex worktree runs validate and isolate the resolved
credential before spend, apply the requested reasoning level to the Codex
process, and fail closed on agent kwargs that the native backend cannot honor.
Per-task `worktree_execution_request.v1.json` records the resolved executable,
requested model/reasoning/sandbox, credential materialization, and process exit
without claiming that the provider accepted those requested settings.

To compare reasoning levels while holding the model fixed, declare the typed
`reasoning_effort` treatment and set per-arm values under `harness_settings`:

```yaml
change:
  kind: rules
  rules:
    treatments:
      - kind: reasoning_effort
    harness_settings:
      reasoning_effort:
        baseline: low
        candidate: max
```

Use the same `eval.baseline_model` and `eval.candidate_model` in the suite.
`reasoning_effort` cannot be mixed with file treatments or `rules.context`;
the plan, runtime, resume path, and Trial Result retain the typed comparison
surface instead of treating it as a generic harness change.

`stet eval rules` is non-destructive by default when a matching rules runtime
already exists. It reuses completed evidence, auto-resumes candidate-phase
partial evidence when Stet can prove the replay is safe, and refuses to discard
partial arm evidence. Use `stet eval status --change-manifest ...` before any
recovery decision, then `stet eval rules repair --change-manifest ... --json`
when the active process has exited or status is stalled. Use `--restart` only
when intentionally discarding existing evidence and starting over.

Fresh rules runs use `--smoke-policy auto` by default: Stet runs one candidate
smoke only when the harness fingerprint needs proof, otherwise status/report
explain the reuse or skip in `smoke_preflight`. Use `--smoke-policy always` to
force smoke, or `--smoke-policy never` / legacy `--skip-smoke-preflight` for an
explicit override.

## Replay-Invalid Smoke

If smoke fails before `compare/experiment.json` with
`no_gold_pass_commands`, `all_commands_ignored_gold_failure_mode_unset`, or
`tests_unknown_all_commands_ignored_gold_failure_mode_unset`, the selected
slice is not gold-valid evidence yet. Do not treat that as model quality, a
rollout decision, or proof that current-checkout tests are broken.

First diagnose the verifier failure. Read `stet eval status
--change-manifest ... --json`, `stet eval report --change-manifest ... --json`,
the failed arm root, and per-task `validation.json` / `task_detail.json`
artifacts. Identify the task IDs, verifier commands, `gold_outcome`,
`gold_failure_mode`, `partial_score_reason`, and stdout/stderr hints. Explain
the likely cause before choosing an action: for example a path-sensitive test,
stale command, missing selector, container-only failure, archived dependency
drift, too-narrow slice, bad generated task, or another concrete replay issue.

Choose a bounded next action from that diagnosis. It may be a different task
slice, adjusted task selection, an already-known gold-valid test command, or an
inspect-only stop when no safe recovery is justified. Relaunch only after the
evidence input changes, or after you can explain why the same input is now
plausibly gold-valid. STET-340 tracks a product-supported gold-replay preflight;
until that exists, preserve inspect-only caveats and avoid rollout claims until
a gold-valid compare completes.

## Default Quality Graders

For non-skill treatments (AGENTS.md, CLAUDE.md, model_update, reasoning_effort,
harness_bundle, docs_glob), `eval rules` automatically includes the repo's
quality graders from `stet.yaml` `quality:` config, or the recommended default
(`craft` + `discipline`) when no quality config exists. This ensures
decision-grade evidence on the first run without requiring post-hoc
`regrade-graders`.

The rules-default profile bundles **11 graders total**: the coding-quality trio
(`equivalence`, `code_review`, `footprint_risk`) plus the full **8 craft +
discipline quality graders** (`clarity`, `simplicity`, `coherence`,
`intentionality`, `robustness`, `instruction_adherence`, `scope_discipline`,
`diff_minimality`).
If the repo pins a `quality:` profile in `.stet/stet.yaml` (e.g.,
`discipline` only), the rules-default eleven are REPLACED by the pinned set —
see
`quality_profile.source` in plan output to confirm which path resolved.
Only the repo root's own `stet.yaml` / `.stet/stet.yaml` is consulted for
`quality:` config; parent directories are never inherited.
Precedence: when the change manifest pins an explicit `graders:` list and the
treatment is not an instruction surface, the arms run exactly that list — repo
`quality:` bundles are not appended. Leave `graders:` unset to get the
quality panel.
This now matches the **leaderboard** quality bundle while keeping the
rules-specific coding-quality trio in front of it.

In plan and runtime output, `graders.grader_profile.source` records how the
profile was chosen: `derived` means it was inferred from defaults (the
recommended bundle plus any `stet.yaml` `quality:` config) because the change
manifest did not pin a profile, and `explicit` means `change.rules.grader_profile`
in the manifest set the graders, evaluator model, or command. Treat `derived`
as the normal first-run posture; `explicit` is the steady state once a repo
pins its grader contract. A third value, `legacy`, may appear on older
manifests that predate the explicit `grader_profile` contract — treat it as
"profile carried forward from a pre-contract manifest" and migrate to
`explicit` when the repo refreshes its rules manifests.

### Grader lifecycle pinning

`stet graders promote` pins the current binary's grader stack (embedded grader
bundle digest, judge prompt-template digest, reducer version) as the live
measuring device at `.stet/grader-profiles/live.v1.json`; promoting from a
dirty-tree build requires `--allow-dirty` and is recorded as
`operator_override`. Once a pin exists, `eval rules` measurement runs stamp
`graders.grader_profile.lifecycle` (plus `lifecycle_id`,
`grader_bundle_sha256`, `prompt_templates_digest`, `reducer_version`) in
runtime and report output: `live` (matches the pin), `candidate` or `scratch`
(explicit calibration opt-in via `STET_GRADER_PROFILE=<name>`; `scratch` when
the binary came from a dirty tree), `drifted` (stack changed, no opt-in), or
`unpinned` (no pin; behavior unchanged). A drifted stack refuses at measurement
launch — set `STET_GRADER_PROFILE=<name>` to run it as a calibration
candidate, or `stet graders promote` to accept the new stack as live.
Plan/status/read paths never refuse; they report the lifecycle instead. Any
non-`live` lifecycle is inspect-only, never decision-grade. `stet graders
status|show` compare the current binary against the pin. Limitation: only
`eval rules` measurement runs enforce and stamp lifecycle; `regrade` and
`batch-grade` re-grading paths do not yet.

The default quality bundle is LLM-backed (`craft` covers `clarity`,
`simplicity`, `coherence`, `intentionality`, and `robustness`; `discipline`
covers `instruction_adherence`, `scope_discipline`, and `diff_minimality`), so
`eval.grader_ai_model_id` must be set in `stet.suite.yaml` (or supplied as
`--grader-ai-model-id`) for any non-skill treatment that auto-bundles them.
`stet eval rules plan` and `stet eval rules` both refuse pre-flight when those
evaluator fields are missing and any LLM-backed grader is bundled. Worked
stanza:

    eval:
      grader_ai_model_id: claude-sonnet-4-6

RewardKit v2.alpha uses the same independent evaluator field plus its runtime:

    eval:
      grader_runtime: v2.alpha_rewardkit
      grader_ai_model_id: claude-sonnet-4-6

Pick an evaluator distinct from the candidate model so the grader is not
grading its own work. Pass `--no-quality` (or set `no_quality: true` on
`eval`) when you intentionally want to drop the auto-bundled craft and
discipline graders. Note that validation-backed runs still bundle
`equivalence` and `code_review` (both LLM-backed), so `--no-quality` alone
does not bypass the preflight; supplying the evaluator stanza is the
straightforward path.

Skill treatments (`skill_diff`) do not receive bundled quality graders; they use
the `skill_workbench` pack instead. See [rules-skill-loop](rules-skill-loop.md)
for skill A/B and skill revision details.

Missing expected quality graders produce an `inspect` verdict with a concrete
`regrade-graders` repair command.

## Skill And Shared-Skill Loops

Skill A/B, skill revisions, `stet eval rules skill`, and shared-skill loop
details live in [rules-skill-loop](rules-skill-loop.md). Keep this file focused
on generic manifest-backed rules rollout mechanics.

## Harness Bundle Guards

For harness-bundle guards, keep the public/private boundary straight:
- `stet.harness/v1` is still the minimal public input manifest.
- Claude Code hooks are represented as Claude settings, not as a Stet hook DSL. Put the customer-authored project settings file at `.claude/settings.json` and declare every repo-local hook script or hook directory in the harness manifest:
  ```yaml
  claude_code:
    settings_path: .claude/settings.json
    hook_files:
      - .claude/hooks/
  ```
  Stet resolves those files from the same baseline/candidate source as the harness manifest, rejects unsafe paths/symlinks/URLs and undeclared repo-local command files, stages them for `agent: claude-code`, and hashes the settings plus hook files and executable modes into `harness_surface`.
- The richer executed evidence lives below that boundary as `harness_surface` inside `rules_runtime.v1.json`, `stet eval report --change-manifest --json`, and `release.v1.json`. Harness-bundle runs use `kind: harness_bundle`; ordinary `agents_md` / `claude_md` runs use `kind: instruction_surface` unless the suite uses the repo default `.stet/stet.harness.yaml` or supplies `eval.harness`, which records `kind: runtime_harness`.
- Hook execution observability is currently conservative: `runner_runtime.v1.json` records the configured hook count, settings digest, hook file digests, executable modes, `execution_status: unobserved`, `failure_category: harness_hook_failure`, zero observed failures/timeouts unless stable telemetry is present, and `observability: session_log_only`. Do not claim hooks improved quality without a completed repo eval and a report showing both quality and runtime deltas.
- If the rules launch also declares `change.rules.search_space: ./stet.search_space.yaml`, the public `stet.search_space/v1` manifest stays requested-contract only while runtime and rules reports project the executed `search_space` object plus `search_space_path` and `search_space_digest` with `source=requested_manifest`. Without that manifest, rules runtime still emits `search_space` with `source=runtime_default` so the effective bounded context is always present. `release.v1.json` carries the same nested `search_space` object and tracks the digest under freshness.
- A rules launch may also declare `change.rules.candidate_identity` with `candidate_id`, `parent_id`, `decision_subject`, `primary_lever`, changed/logical surfaces, changed artifacts, and optional `compound.declared`. Runtime writes `candidate_identity` into `rules_runtime.v1.json`, rules reports, check-ins, plan output, and Trial Result context. `valid_one_lever_treatment` is decision-usable for the declared surface; `inspect_only_declared_compound_treatment` and `inspect_only_adjacent_surface_drift` are diagnostic; `invalid_search_space_violation` and `invalid_undeclared_compound_treatment` block rules launch before spend when a requested search space proves the identity invalid.
- `manifest resolve` does not emit `harness_surface`, `search_space`, staged manifest paths, or other runtime-only provenance.

## Receipt

For a new queue-driven `stetd` run, `done` is backed by the run record's
`trial_result_ref`, not only the mutable `eval_report_path`. The ref is bound to
the exact `run_id` and request digest and names immutable report bytes by
run-relative object path, SHA-256, and byte length. After automatic resume,
`stetd` adopts the current rules-root report and seals that same admitted byte
sequence; a missing, stale, foreign, or changed report fails closed instead of
requiring an operator to rerun `eval report` or refresh artifacts manually.

```text
STET :: RULES REPORT

answer      safe
confidence  medium
phase       report
compare     candidate vs baseline
sample      32 tasks
delta       pass +1pp  equiv +5pp  cost -8%
driver      candidate improves equivalence and cost without failing guardrails
holdout     decision_grade
promotion   ready_to_promote
evidence    .stet/rules/stet.change.yaml
why         Promote is next only because the Trial Result links a clean holdout
            and reports promotion_status=ready_to_promote.
recommend   promote release state
command     stet promote --change-manifest .stet/rules/stet.change.yaml --reason "..."
other       inspect deeper evidence before rollout mutation; stop without changing rollout state
```

Release warning codes carried in receipts include `default_branch_fallback`:
surfaced when the change manifest does not pin an explicit baseline source and
the rules launcher fell back to the repo's default branch. It is informational,
not blocking; pin `context.baseline.source` explicitly in the change manifest
to silence it.

Common next steps:
- `promote`: `stet promote --change-manifest .stet/rules/stet.change.yaml --reason "..."`
- `promote override`: `stet promote --change-manifest .stet/rules/stet.change.yaml --reason "..." --allow-inspect` when trust remains `inspect` and the operator is intentionally overriding the gate
- `repair compare`: `stet eval rules repair --change-manifest .stet/rules/stet.change.yaml --json` when the persisted rules runtime exists but the canonical Trial Result is incomplete; it never reruns a model. For a `patch_repair_required` blocker, reuse the captured patch with the emitted `stet runs repair-patches --out <arm-root>` command; for `arm_relaunch_required`, inspect the transient empty-cell receipt and opt in with `--relaunch-arm`. `resume` remains accepted as a compatibility alias. Repair cannot recover a terminal arm failure: when status/report emit a `repair` block with code `RULES_COMPARE_ARM_FAILED` or `RULES_ACTIVE_ARM_FAILED`, inspect the failed arm root, address the harness failure (auth, config, missing bundle, etc.), then relaunch instead of repairing
- `relaunch arm`: when one arm lost every cell's `agent.patch` to a transient single-arm wipeout (e.g. an HTTP 429 that left results+validation present but `agent_no_patch`/empty patches and no arm summary), plain `repair`/`resume` stays non-spending and emits an `arm_relaunch_required` blocker; rerun `stet eval rules resume --rules-root <dir> --relaunch-arm candidate` to relaunch only that arm's empty cells while reusing every good cell and the sibling arm byte-for-byte. Accepts a comma list and repeats (`--relaunch-arm candidate,baseline`) or `all`; it spends tokens. Prefer it over `--restart`, which discards everything
  When validation never started, relaunch is offered only when the selected trial's matching, regular in-root `result.json` records exact `infra_runtime_error`; timeout, integrity, verifier, malformed, mismatched, or symlinked evidence remains non-relaunchable.
- `retry graders`: use the `repair-ai-coverage` or `regrade-graders` command emitted by report/status; add `--parse-retries N` for saved grader prompts that failed JSON/schema parsing, and keep the emitted `--grading-timeout` for timeout-gapped custom graders
- `restart`: `stet eval rules --change-manifest .stet/rules/stet.change.yaml --suite-manifest .stet/rules/stet.suite.yaml --restart` only when the operator intentionally discards existing rules evidence for that change manifest

## Running Rules Check-In

When the rules flow is still running, use the same running/check-in contract as
plain `stet eval status`, but include the manifest path and current phase.

## A/B Testing AGENTS.md, CLAUDE.md, or .claude/rules

The rules flow is the preferred path for A/B testing AGENTS.md or CLAUDE.md.
It provides full provenance, release lifecycle integration, and writes the
treatment content directly to the container filesystem so the agent reads the
correct version from disk at runtime.

With `eval.grader_runtime: v2.alpha_rewardkit`, arm manifests and task details
preserve the resolved AGENTS.md identity separately from the fixed grader
contract. This attributes artifact-quality movement to the instruction change
without letting candidate instructions rewrite their own rubric. A clean
one-lever run is measurable immediately, but remains inspect-only until a
protected same-model AGENTS.md discrimination certificate matches the exact v2
grader profile.

If the work is an iterative wording search, run cheap probes only to discard
obviously bad drafts. As soon as one draft becomes the current best candidate,
switch back to this rules flow before reporting that the draft is better or
ready for rollout.

### Change manifest

```yaml
version: 1
schema: stet.change/v1
name: test-agents-md-update
change:
  kind: rules
  rules:
    treatments:
      - kind: agents_md    # or claude_md
```

Context defaults: baseline reads from the default git branch (committed
version), candidate reads from the working tree (uncommitted edits). Override
with explicit `context.baseline` / `context.candidate` blocks if needed.

For a predeclared `agents_md` or `claude_md` on/off study whose baseline must
be empty even when the baseline ref contains the file, declare
`baseline_content: ""` on that treatment. The plan and runtime receipts record
`baseline_content_source: explicit_content` and its SHA-256; this is
incompatible with frozen-baseline reuse, so run a fresh baseline arm.
If AGENTS.md or CLAUDE.md is new in the candidate and absent at the baseline
ref, rules treats the baseline instruction file as empty; keep using this flow
instead of switching to config-diff.

### Suite manifest

```yaml
version: 1
schema: stet.suite/v1
repo: .
selection:
  mode: rev_range
  rev_range: main~5..main
  task_ids:            # optional targeted rerun slice
    - flux-pr-1234
    - flux-pr-5678
eval:
  dataset: .stet/dataset
  baseline_model: model:sonnet 4.6
  candidate_model: model:sonnet 4.6
  grader_ai_model_id: claude-sonnet-4-6
```

Dataset builds write `repo.repository_slug` into each task from the suite repo's
change-request remote. Ensure `origin`, or `--change-remote`, points at the
canonical hosted repo before materializing a dataset.

If `stet context` or a prior completed run gives you a compatible frozen
baseline, use it in the suite manifest before launching:

```yaml
eval:
  dataset: .stet/dataset
  baseline: .stet/baselines/my-capability.json
  candidate_model: model:sonnet 4.6
  grader_ai_model_id: claude-sonnet-4-6
```

Fresh `baseline_model` evidence is for first baselines, stale or invalid
baselines, incompatible task slices / harness surfaces / grader sets, or an
explicit release-gate need for new matched baseline evidence. Otherwise, the
frozen baseline is the token-saving default.

Use the same model for both arms when testing instructions, not the model.
Model fields are selectors, so use `model:<name or alias>` rather than a raw
model string.

Suite manifest paths: `eval.dataset:` (and other path fields) are resolved
against the manifest's base directory. For a suite that lives under a `.stet/`
directory — the recommended layout — that base is the repo root (the parent of
the nearest `.stet` ancestor), so a suite at `<repo>/.stet/rules/stet.suite.yaml`
uses `dataset: .stet/dataset` to point at `<repo>/.stet/dataset`. A suite that is
not under any `.stet` ancestor anchors relative paths at its own directory
instead, so keep suites under `.stet/` to get repo-root anchoring. The schema
does not support `${repo}` interpolation. For fixtures, leave the suite manifest
in place rather than copying it, and reference it via
`--suite-manifest /absolute/path/to/fixture/stet.suite.yaml`; copying detaches
the manifest from its repo-anchored baseDir and breaks relative paths.

Selection precedence: when `eval.dataset` points at a pre-built dataset, plan
and `eval rules` take task IDs from that dataset, so the `selection:` block may
be omitted entirely. If you do include a `selection:` block it must still be
valid — a present `mode` is still schema-checked (e.g. `rev_range` still
requires `selection.rev_range`) — but its `mode` does not change which tasks
run. `selection.mode: rev_range` only takes effect when no
`eval.dataset` is set, in which case Stet uses the rev range to discover tasks
fresh. To narrow a pre-built dataset to a specific
slice, use `selection.task_ids` (or repeated `--task-id` on plan/launch);
changing the rev range in a manifest that also sets `eval.dataset` will not
shift which tasks run.

`eval.grader_ai_model_id` is required for AGENTS.md / CLAUDE.md (and any other
non-skill) rollouts: rules launches auto-bundle the craft + discipline LLM
graders, and `stet eval rules plan` and the launch refuse pre-flight if the
evaluator model is missing. Pick a different model from the candidate so the
grader is not grading its own work. Pass `--no-quality` (or set
`no_quality: true` on `eval`) only when you intentionally want to drop the
auto-bundled graders.

When Harbor needs runtime settings such as larger pod memory, put them in the
repo's `.stet/stet.harness.yaml`; suite-backed rules runs apply that canonical
manifest automatically. Use `eval.harness` when the suite should point at a
different harness manifest:

```yaml
eval:
  dataset: .stet/dataset
  baseline_model: model:sonnet 4.6
  candidate_model: model:sonnet 4.6
  harness: .stet/high-memory.harness.yaml
```

Harbor runs default the environment build/start timeout multiplier by backend:
`1.5` on local Docker, `4` on sandbox backends (any non-docker `--env`, e.g.
`daytona`, whose sandbox creation performs a declarative image build inside the
start window). Override it for an unusually heavy environment with
`--harbor-arg "--environment-build-timeout-multiplier 6"` or the equivalent
`runner.harbor_args` entry; values must be greater than zero and no more than
`8`. Note an explicit override replaces the backend default, so a value below
`4` narrows the sandbox ceiling. On sandbox backends the validation time budget
is automatically widened by the environment-start ceiling, so `--time-budget`
keeps meaning time for verification work itself.
If startup still reaches Harbor's exact environment-start timeout, Stet
records a terminal infra cell with no agent or patch attempt, continues sibling
cells, and excludes that cell from missing-grader coverage.

Claude Code's own per-command ceiling backgrounds any build or test suite that
outruns it. Set `STET_AGENT_COMMAND_TIMEOUT` to a Go duration such as `30m` to
raise it for every Claude Code arm on both the Docker-Harbor and worktree
backends; unset or `off` keeps the CLI default, and any ambient host
`BASH_*_TIMEOUT_MS` is ignored either way. Zero, negative, unparsable, and
over-6h values fail the run instead of degrading silently.

Rules reports include each compare arm's effective runner settings when Stet
has them. If a Claude Code compare emits
`harbor_claude_code_concurrent_setup_cache_skew`, treat setup-only arm failures
as infrastructure risk first: Harbor `--force-build` still reuses Docker
layers, so the candidate arm may start installer-heavy containers more
synchronously than the baseline. Lower `--harbor-concurrency` to `2` and use
`runner.harbor_args` memory overrides before rerunning.

When evaluating Claude Code hooks, keep the hook files repo-relative and
customer-authored under `.claude/`. Stet stages `.claude/settings.json` and the
declared `hook_files` for Claude Code and invalidates cached evidence when any
declared hook file digest or executable mode changes. Hooks that intentionally
transform patches, validation inputs, or scoring artifacts are outside this
first-cut contract.

This applies the same runner config to both arms. It is runtime config, not the
candidate treatment. Use `change.rules.harness` only with a `harness_bundle`
treatment when the harness itself is the thing being evaluated. Do not add
`runner:` to `.stet/stet.yaml`.

When you already froze the baseline evidence with `stet baseline freeze`, replace
`baseline_model` with the benchmark baseline reference:

```yaml
eval:
  dataset: .stet/dataset
  baseline: .stet/baselines/my-capability.json
  candidate_model: model:sonnet 4.6
```

`eval.baseline` is mutually exclusive with `eval.baseline_model`. In this mode
`stet eval rules` materializes the frozen benchmark baseline, runs only the
candidate arm fresh, applies candidate-side treatments and overlays, records
`frozen_baseline` provenance, and skips baseline phases.

Prefer this mode for A/A repeats, candidate repairs/reruns, and iterative
candidate work whenever the frozen reference is still compatible. Treat a fresh
baseline arm as the explicit exception, not the default. When reuse is
incompatible, follow the freshness, slice, validity, and provenance next action
first; do not use fresh baseline spend to paper over a wrong slice, invalid
frame, or missing required coverage. Use `--force-fresh-baseline` only for a
compatible task slice where the operator intentionally needs fresh matched
baseline evidence against the current harness surface.

The same frozen-baseline reuse can also be declared in the change manifest, which
keeps the run reproducible from the manifest alone (no `--baseline` side-channel
flag needed):

```yaml
change:
  kind: rules
  rules:
    frozen_baseline:
      path: .stet/baselines/my-capability.json
    context:
      candidate:
        source: working_tree
    treatments:
      - kind: agents_md
```

`change.rules.frozen_baseline` is mutually exclusive with
`change.rules.context.baseline`, and conflicts with `suite.eval.baseline` at
lowering time. The CLI `--baseline` flag is still accepted for backcompat but
must resolve to the same absolute path as the manifest declaration; mismatched
values fail with a field-specific error.

#### Baseline freshness gate (STET-375)

A frozen benchmark baseline is a snapshot of grader scores against a specific
harness surface (AGENTS.md, CLAUDE.md, skills bundle). When the surrounding
harness changes between freeze time and replay time, the comparison is
measuring harness drift rather than the candidate change. To make that
visible:

- `stet baseline freeze` records the baseline-arm harness surface digest on
  the baseline via `--harness-surface-digest` / `--harness-surface-kind`. The
  digest lives on the rules runtime artifact that produced the run you are
  freezing. The artifact path is content-addressed (under
  `.stet/eval-rules/<hash>/rules_runtime.v1.json`), so discover it from the
  `evidence.rules_runtime_path` field of `stet eval report --json` rather
  than hand-rolling the directory layout. For example:

  ```bash
  CHANGE=.stet/rules/stet.change.yaml
  RUNTIME=$(stet eval report --change-manifest "$CHANGE" --json \
    | jq -r .evidence.rules_runtime_path)
  DIGEST=$(jq -er '.harness_surface.baseline_digest' "$RUNTIME") || {
    echo "error: $RUNTIME has no harness_surface.baseline_digest; rerun stet eval rules to produce a post-STET-375 runtime artifact before freezing" >&2
    exit 1
  }
  KIND=$(jq -er '.harness_surface.kind' "$RUNTIME")
  stet baseline freeze \
    --from "$(dirname "$RUNTIME")/compare/arms/baseline" \
    --name my-baseline \
    --harness-surface-digest "$DIGEST" \
    --harness-surface-kind   "$KIND"
  ```

  `--from` must point at the baseline arm root (`.../compare/arms/baseline`),
  not the compare root: `stet baseline freeze` resolves the benchmark baseline
  from a single arm's `manifest.json` + `reports/summary.json`. Pointing at the
  compare root would fall back to a snapshot freeze that silently drops the
  `--harness-surface-*` flags and leaves the gate at `cache_status=unknown`.

  The `jq -er` guard is load-bearing: with plain `jq -r`, a pre-STET-375
  runtime artifact (`baseline_digest: null`) yields the literal string
  `"null"`, which gets recorded as the digest and produces a nonsensical
  `stale_detected` reason on every subsequent run. `-e` makes `jq` exit
  non-zero on null so the freeze fails cleanly instead.

  Baselines frozen before this gate, or frozen without these flags, replay
  with `cache_status=unknown`.
- Each `stet eval rules` run with `--baseline` recomputes the current harness
  surface's baseline-arm digest, compares it to the recorded one, and labels
  the baseline arm's `cache_status` in `eval_report.v1.json`:
  - `hit` — digests match; frozen replay is sound
  - `stale_detected` — digests diverge; a `WARNING` is logged and a
    `Baseline cache_status` line appears in `stet eval status`
  - `unknown` — recorded or current digest unavailable
- The gate is soft: it never blocks the run. Before bypassing reuse, read
  `decision_receipt.baseline_freshness.next_action` or
  `evidence.baseline_freshness.next_action` from the report evidence; status may
  only expose the cache-status line unless it embeds the report/check-in payload.
  To break out of a confirmed stale-baseline loop on a compatible slice, pass
  `--force-fresh-baseline` to `stet eval rules`; the flag ignores the frozen
  snapshot and runs the baseline arm fresh against the current harness surface.

### Run

```bash
# Edit AGENTS.md or CLAUDE.md (don't commit yet)
# Add --baseline .stet/baselines/<name>.json when a valid frozen baseline exists.
stet eval rules \
  --change-manifest .stet/rules/stet.change.yaml \
  --suite-manifest .stet/rules/stet.suite.yaml
stet eval status --change-manifest .stet/rules/stet.change.yaml
stet eval report --change-manifest .stet/rules/stet.change.yaml --json
```

CLI `--baseline .stet/baselines/my-capability.json` may override the suite
baseline and takes precedence over `eval.baseline`, but it cannot be combined
with `--baseline-model`. If `stet eval rules plan` reports a reusable baseline
and no incompatibility, carry that baseline into launch instead of spending a
fresh baseline arm.

### How file overlays work

For `agents_md` and `claude_md` treatments, Stet stages file overlays outside
`/app`, installs them into the Harbor workspace, and avoids Jinja2 prompt
injection. For `skill_diff` treatments under `.agents/skills/...` or
`.claude/skills/...`, Stet stages the baseline/candidate content through the
repo-managed skills filesystem envelope so the agent sees a normal skill file.
Rules/compare launches also require the agent to load the staged `/skills/...`
copy before task work, and report/status evidence distinguishes activated
skill use from mounted-or-listed-only packaging evidence.
`docs_glob` remains prompt-template context for now because filesystem staging
would need explicit add/delete semantics when glob match sets differ by arm.

The same file overlay mechanism applies across all entry points:
- `stet eval rules` (manifest-backed)
- `stet eval config-diff` (when the file is AGENTS.md or CLAUDE.md)
- `stet eval compare --baseline-file/--candidate-file` (when `--logical-path`
  is AGENTS.md or CLAUDE.md)

Symlinks (e.g., `AGENTS.md -> CLAUDE.md`, or the reverse `CLAUDE.md -> AGENTS.md`
that many real repos use) are followed transparently during baseline/ref and
working-tree resolution; either direction is supported. Harbor stages overlay
content outside `/app`, then installs it through the existing symlink target
when the destination is a symlink, so the agent sees the convention file as a
symlink rather than a regular file copy. The installed overlay is committed
into the task image's treatment baseline, so captured agent patches should
contain only the agent's work, not the treatment overlay itself.

### Claude Code project rules (.claude/rules)

`claude_rules` is a first-class treatment kind for A/B testing Claude Code
project rules under `.claude/rules/**/*.md`. Declare it in the change manifest:

```yaml
change:
  kind: rules
  rules:
    treatments:
      - kind: claude_rules
```

The path is fixed to `.claude/rules`; `glob` and `selector` are rejected. The
tree is walked **recursively** (`.claude/rules/**/*.md`), so add, edit, delete,
and nested rule files all flow through as file overlays.

Rule files are **physical files in a git repo**, not inline manifest content.
Stet resolves them from the suite's `repo:` at the baseline git ref and from the
working tree at candidate, then stamps each task arm with the matching overlay.
This makes the suite `repo:` invariant load-bearing: the worktree backend
resolves each task's `base_commit` against that same `repo:`, so point `repo:`
at a clone that carries the dataset's full commit history. A separate
instruction repo without the base commits will not resolve.

`claude_rules` is **Claude-only**: it forces both arms to the `claude-code`
harness provider (`agent.name: claude-code` in `stet.harness.yaml`).

Activation is observed, not assumed. Stet injects a neutral observer hook into
the repo's existing `.claude/settings.json` (merging, not overwriting) that
records `InstructionsLoaded` events. Each evidence record carries `load_reason`
(`session_start` for unscoped rules, `path_glob_match` for scoped rules),
`file_path`, and Claude Code version. A rule with YAML frontmatter
`paths: ["v2/**/*.go"]` is scoped: it activates only when the agent opens a
matching file. Unscoped rules (no frontmatter) load at `session_start`.

Isolation is guaranteed by construction: agent worktrees execute in external
mode-0700 directories outside the source repo, so the baseline arm cannot
inherit candidate rules from the source checkout. Verified: baseline
`InstructionsLoaded` logs contain only the staged baseline rules, with no
source-repo ancestor leak.

`.claude/settings.json` gotcha: do **not** add a `permissions.allow` block
there. Claude Code's untrusted-worktree mode (`--permission-mode auto`, no trust
dialog) refuses to honor `permissions` blocks, which produces empty agent
patches. Use only the injected hook (or leave it `{}`).

v1 exclusions (not yet supported): `@import` syntax in rule files is fail-closed
(rejected); symlinks under `.claude/rules/` are fail-closed; only project rules
under `.claude/rules/` are supported (no user/managed/plugin rules); the
`config-diff` path does not apply to `claude_rules`; the workbench
artifact-replay / monitor-replay path is not wired for `claude_rules` (rules-flow
`eval rules repair`/`resume` is supported on the same footing as other
instruction treatments).

## Decision Semantics

Rules receipts should always explain:
- what happened
- why the result is `safe`, `not safe`, or `inconclusive`
- what the next keyed action does to rollout state
