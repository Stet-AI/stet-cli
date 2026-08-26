# Full Evals

Inherits [operator-contract](operator-contract.md) for receipt format and
next-step recommendations.

```
discover ──► build ──► eval run ──► status ──► report
                                      │          │
                                    wait     verdict
                                              ├─ winner ──► gate
                                              ├─ mixed ──► inspect
                                              └─ rerun ──► rerun
```

Use this when the user needs a reusable benchmark, explicit task selection, or
multi-model comparison with more than smoke-level coverage.

## Repo Onboarding

For the complete onboarding flow, see
[onboarding](onboarding.md).

This reference covers the terminal receipt patterns and commands used in onboarding that
also appear in dataset and full eval flows.

When onboarding produces a real artifact, report it with a compact
instrument-style summary and one recommended next step, for example:

```text
STET :: DATASET

answer      starter slice ready
confidence  medium
step        onboard -> probe
funnel      150 scanned -> 18 passed discover -> 9 build-ready
dropoff     131 rejected before build
            top: no_test_changes 72, llm_gate_fail 41, oversize 18
build       9 materialized, 3 skipped
            top: unsafe_external_symlink 3
coverage    auth, cli, config
difficulty  easy 3, medium 4, hard 2
gap         db
setup       Docker-backed local test check passed on one representative task
why         Smoke is next because the slice is representative enough to
            calibrate, but still exploratory evidence rather than a locked
            benchmark.
recommend   smoke this starter slice
command     stet eval smoke --dataset ... --models "..." --json
other       approve tasks for probe without running now; stop with recommendation only
```

Common next steps:
- `approve`: accept the proposed starter slice; locked for next run
- `smoke`: `stet eval smoke --dataset ... --models "..." --json`
- `probe`: approve and launch `stet probe --dataset ... --model "..." --json`

When the flow is active but not finished, use a running terminal receipt:

```text
STET :: BUILD STATUS

step        suite build
state       running
health      active
root        .stet/dataset
progress    12/34 tasks materialized
eta         unknown
confidence  medium
why         Wait is next because build is still materializing valid tasks and
            has not crossed into a no-progress state.
recommend   wait and check build status again
command     <same status command for this build root>
other       inspect build artifacts if progress flattens; stop with this status read
```

## Quickest Larger-Scale Entry

```bash
stet eval smoke --repo . --models "opus 4.6,sonnet 4.6" --tasks 30 --keep --json
```

Use this before a full build if the user mainly wants a first directional read.

Smoke and run summaries should always state:
- verdict
- confidence
- main differentiator
- main risk
- why this next action is next

## Reusable Dataset Flow

```bash
stet init --repo . --ai-provider <codex|claude|gemini|cursor> --test "<repo test cmd>"
stet suite discover --repo . --rev-range main~50..main
stet suite build --repo . --manifest .stet/discover-manifest.yaml --workers 4
stet eval run --dataset .stet/dataset --models "opus 4.6,sonnet 4.6" --out .stet/eval-output
stet eval status --out .stet/eval-output --json
stet eval report --out .stet/eval-output --json
```

Before a large cohort, `stet eval prebuild --dataset <dataset> [--out <dir>]
[--workers N] [--harbor-arg "<arg>"]...` builds every task environment once
through the same environment-build path `stet eval run` uses, with no agent and
no model spend. It writes `prebuild.v1.json` under `--out` (default
`<dataset>/prebuild`) with a per-task built/failed row and exits non-zero if any
task fails, so a broken environment shows up before it burns cells. Pass the
same `--harbor-arg` values you intend to run with; reuse on the following run is
Harbor's own content-hash image naming, not a Stet-side skip.

`stet eval run` keeps task selection canonical and sorted, while harness
dispatch is shuffled by default with a generated seed recorded in
`manifest.json`. Use `--task-order-seed <seed>`, or suite manifest
`eval.task_order_seed`, when you need a named replay seed; task-selection
evidence stays sorted for comparison and replay. Prefer suite manifest
`eval.workers`, `eval.model_workers`, `eval.harbor_concurrency`, and
`eval.harness_cli_cache` for stable throttling/cache policy; use matching CLI
flags only for one-off overrides.

For Docker-free local verifier execution, pass
`--harbor-backend worktree` and optionally use `--worktree-keep`,
`--worktree-allow-pre-install`, `--worktree-install=false`, and
`--worktree-concurrency N` (`0` uses the default; the worktree path requires
`--repo`). That flag is the operation-wide cell slot pool shared across
treatment arms, not a per-arm cap. Harbor `--model-workers` still defaults to
1; when the slot budget is greater than 1, Stet raises it so both arms can
run at once, then clamps to the live arm count. Finished worktree cells start
`stet eval agent` while other cells are still generating; synthesis and
qualified grading still wait for the full receipt set. Base and gold
verifier receipts are consumer-shaped package authority computed once per
immutable task-package identity (source/base, gold+test patches, typed argv,
sealed module cache, network posture, verifier schema, runner backend, and
Harbor pin for docker) and stored with the dataset as `verifier_result.v1.json`.
Later arms and later comparison `--out` roots reuse that corpus authority and
run candidate only; identity drift requalifies. Docker/Harbor uses the same
receipt layout, namespaced under `consumer-reference/docker` with
`reference-docker` eval-out mirrors. Only durable gold-pass and expected-fail
base receipts are stored; infrastructure retries stay live. Candidate receipts
stay per arm. Docker remains the default backend.

For Docker Desktop hosts, do not raise all concurrency knobs together. Use:

```bash
stet eval run ... --model-workers 1 --harbor-concurrency 4 --workers 5 --command-workers 1
```

for a Codex-heavy first full run after cleanup. For Claude Code, prefer
`--harbor-concurrency 2`, especially for compare/rules flows. If increasing
throughput, change one axis at a time and monitor Docker.

`--workers` is an alias: it sizes the validation pool and the custom-grader
pool together. Size them independently with `--validate-workers` and
`--grader-workers`; either one overrides `--workers` for its own pool while the
other keeps the alias value. `--harness-concurrency` is the backend-agnostic
cell slot budget and overrides `--harbor-concurrency` / `--worktree-concurrency`
when set. On a remote Harbor env (`--harbor-arg "--env daytona"`) the slot
budget defaults to 16 rather than the local Docker 4, arms overlap two at a
time by default, and each arm keeps the full requested cell width instead of
dividing it.

`--disk-floor-mb` (default `6144`) aborts the run when free space on the output
root's filesystem reaches that many MiB, or is projected to within one 8s poll
at the observed burn rate. The abort is recorded as infrastructure, not as model
failures: `run_aborted_infra.v1.json` under the run root carries the
`infra_disk_exhaustion` class plus the floor, low-water free space, and whether a
Time Machine backup was running. The run root stays resumable — free space and
re-run the same command. `--disk-floor-mb 0` (or `STET_DISK_FLOOR_MB=off`)
disables the guard. `--disk-floor-mb 0` wins outright: an ambient
`STET_DISK_FLOOR_MB` never re-arms a guard turned off on the command line.
Otherwise `STET_DISK_FLOOR_MB` overrides the flag floor host-wide. Every
override or discarded value is logged on stderr, as is the volume actually
being protected.

Machine-readable default:
- Use `stet eval status --json` for health, liveness, and smoke/full lineage.
- Use persisted `eval_report.v1.json` when present, or
  `stet eval report --json` when it must be generated, for the interpreted
  Trial Result.
- Read `decision_receipt` for the recommendation (verdict) and next action, then
  `trial_context` for task corpus, task selection, Harness Surface, Search
  Space, baseline/candidate, supporting evidence, freshness, and machine
  recommendation.
- For per-model comparison truth, prefer `runs.<model>.decision_metrics` from
  summary/report surfaces. Treat `validation_metrics` as legacy aliases and
  detailed counters.
- Read arm provenance from persisted manifest/runtime/summary projections in
  canonical reports: plugin overlays expose sanitized identity digests, CLI
  cache records requested/effective mode, and grader coverage keeps requested
  IDs plus summary-derived per-grader task counts/status. Legacy roots leave
  unavailable provenance absent; do not reconstruct it from CLI arguments.
- For per-task authority, prefer `task_decision.json`, then `task_detail.json`
  and `trajectory.json` for inspectability.
- In Harbor-backed roots, a flat trial dir with `superseded_trial.v1.json` is
  preserved debug/telemetry evidence, not canonical scored authority. Follow its
  `authoritative_results_path` and `authoritative_trial_dir` before judging the
  scored patch/test outcome.
- Exact Harbor environment-start and pre-execution agent-setup timeouts are
  per-task `fail_infra/setup_failed_before_agent` receipts, not agent no-patch
  outcomes. They produce no patch, skip validation/grading for that cell, and do
  not stop healthy siblings; near matches keep legacy handling.

For patch-present cells that need verifier or evidence repair, keep `--out`
pointed at the canonical root and use `stet runs repair-patches --task-id ...`.
This reuses the existing model-under-test `agent.patch`, reruns
validation/evidence repair, and regenerates the merged summary without a model
rerun. Use raw `stet eval run --task-id ... --stitch-rerun` only for selected
cells that lack usable patch evidence and truly need a fresh model run. When a
stitch-rerun's in-scratch validate/grade partially fails, Stet switches a cell
only after its exact selected trial's patch, validation, and provider-native
trajectory/session evidence are retained in canonical. Missing selected provider
evidence leaves the prior canonical cell authoritative and records the cell in
`pending-stitch.v1.json`; Stet never borrows a sibling or superseded trial's
transcript. `stet eval status` surfaces the recovery command.

When comparing a model whose outputs will be judged by LLM-backed graders,
persist the evaluator model in the suite manifest so reruns keep the same
provenance:

```yaml
eval:
  grader_ai_model_id: gpt-5.4
```

Provider-native structured custom grader output is the default. Use the
shell-text evaluator only when you need a legacy explicit command:

```yaml
eval:
  grader_runtime: shell_text
  grader_ai_cmd: CODEX_MODEL=gpt-5.4 codex exec --skip-git-repo-check --sandbox read-only -
  grader_ai_model_id: gpt-5.4
```

Stet infers `codex_cli` or `claude_code` from the grader model; set
`eval.grader_provider` only when inference is ambiguous. Use
`eval.grader_runtime: shell_text` with `eval.grader_ai_cmd` only when forcing
the legacy shell-text evaluator. Provider-schema mode records the
runtime/provider separately instead of falling back to the arm model command.
Cursor (and other non-codex/claude models) have no provider-schema grader
runtime — grade them via `shell_text` plus an `agent ... --grader-ai-cmd`
wrapper; see `rules-flow.md` for the Cursor grader bridge.

Before `stet init`, the agent should inspect repo evidence and decide the test
commands itself. Treat `stet init` as config persistence, not as the authority
that decides the repo's test setup.

`stet suite build` strips tracked symlinks that escape the repo root. Unrelated
external links no longer poison the dataset, but diffs that edit those paths
still stop at patch preflight.

If the repo has low test co-change but trustworthy repo-wide test commands, use
`stet suite discover --allow-no-test-changes ...` to admit repo-tests-only
tasks. Those tasks keep `test.patch` as an artifact, record
`has_test_patch: false`, require gold to pass the repo tests, and skip F2P with
`validation.f2p_status: repo_tests_only`.

## Rules-Backed Rollout

Use this when the repo already has change and suite manifests and the operator
wants a formal change-control path.

```bash
stet manifest resolve --change-manifest .stet/rules/stet.change.yaml
stet eval rules --change-manifest .stet/rules/stet.change.yaml --suite-manifest .stet/rules/stet.suite.yaml
stet eval status --change-manifest .stet/rules/stet.change.yaml --json
stet eval report --change-manifest .stet/rules/stet.change.yaml --json
```

For rules-backed launches, put durable reproducibility knobs in the suite
manifest under `eval:` (`task_order_seed`, `workers`, `model_workers`,
`harbor_concurrency`, `harness_cli_cache`). The same `stet eval rules` CLI
flags override suite values for a temporary launch.

## Rules

- Repo onboarding starts with agent-selected repo tests plus an authored
  `.stet/harbor.Dockerfile` referenced by `.stet/stet.harness.yaml`, then
  `stet init` when repo config is missing, then `stet suite discover` +
  `stet suite build`, not a full `stet eval run`.
- `stet eval smoke` is the canonical quick first-run wrapper. It gates the trial
  behind a contract probe that checks, in under two minutes, that the sandbox
  starts on the configured backend, the agent's provider endpoint is reachable
  from inside it, and the grader runtime answers. Use `--probe` to run only the
  probe (`--json` emits `stet.eval_smoke_probe.v1` with a typed reason and next
  action per step), and `--skip-probe` to run the trial without the gate.
- `stet eval run` is the canonical public home for multi-model H2H execution.
- `stet eval run` accepts repeatable `--grader <id|bundle|rubric.yaml>` with
  the same explicit-wins-merge semantics as `stet eval compare` and
  `stet runs regrade-graders`: omitting `--grader` preserves prior repo
  quality-config behavior; supplying `--grader` overrides the repo config for
  this run.
- Fresh `stet eval rules` defaults to `--smoke-policy auto`: smoke runs only
  when the candidate harness fingerprint needs proof, and status/report expose
  `smoke_preflight` receipts for run/reuse/skip decisions. Use
  `--smoke-policy always` to force smoke, or `--smoke-policy never` / legacy
  `--skip-smoke-preflight` for an explicit override.
- If the model run and validation complete but the custom evaluator loses auth,
  quota, times out, or hits a known transport outage, Stet exits 0 with
  `grader_enrichment.status=repair_required` in `runtime.v1.json`. Treat that
  typed status—not the exit code—as authoritative; `stet eval status --json`
  lists parked cells and emits the exact `stet eval rules resume ... --json`
  recovery. Restore evaluator access, then resume to regrade only those cells;
  it does not rerun the coding model. Unknown/schema/config grader errors still
  fail the run.
- Read the parked cause before repairing it. Auth is classified from the
  evaluator's own message text, not from its output's field names, so a Claude
  grader that exits non-zero after exhausting structured-output retries parks as
  a retryable grader failure and resume simply retries it — no credential work.
  Only a cell whose evaluator actually reported an auth, login, usage-limit, or
  quota failure parks as `evaluator_auth`.
- To compare reasoning levels, keep the model fixed and use first-class
  reasoning arms: `stet eval run --dataset <dataset> --model <model> --reasoning-efforts max,xhigh,high,low --out <out>`.
  Add `--pinned-task-source` and `--pinned-dataset-key` when reusing prior Stet
  history. Do not repeat the same model under `--models` for reasoning tests.
  For no-spend reporting across three or more completed arms, use
  `stet eval compare --multi-arm` and set
  `--comparison-surface reasoning_effort`. Use `model_reasoning_bundle` only
  when model and reasoning both change.
- To A/B a pre-baked agent plugin/hook/MCP overlay (Caveman, Ponytail, RTK,
  Context Mode), add `--plugin-overlay <dir>` to a single-arm `stet eval run`
  (one `--models` entry). The dir needs a `stet-plugin-overlay.json` manifest
  declaring activation markers; `agent` defaults to `claude-code`, and Codex
  overlays should set `"agent": "codex"` with markers under `.codex/`. Stet
  merges it into the run's agent `HOME`/`CODEX_HOME`, forces required binaries
  onto `PATH`, preserves package symlinks that resolve within the overlay (while
  rejecting absolute, dangling, or escaping links), and records a typed
  `plugin_not_active` failure (never a silent
  clean run) if activation isn't observed. It is a single-arm run-config input,
  not a compare treatment — combine arms offline. Works in worktree and Harbor
  backends. Worktree overlay arms first run one real-agent canary and write
  `treatment_admission.v1.json`; widening requires active marker/transcript
  evidence. Each worktree task writes `treatment_execution.v1.json` referencing
  that admission receipt, and an inactive or unknown receipt makes a zero-byte
  patch an infrastructure/treatment failure rather than `agent_no_patch`.
  Harbor staging can prove the generated image inputs but the host cannot prove
  the container's effective PATH; that dimension is `unknown` unless an
  in-container probe supplies evidence.
- If multiple experiment arms request the same explicit `model_key`, read the
  manifest for the effective keys; Stet disambiguates them before writing run
  and validation artifact paths.
- `stet runs repair-patches` is the supported patch-present repair path for an
  existing finished run root; it resolves the model patch at either the canonical
  `<task-id>/<trial>/agent-logs/agent.patch` layout or the raw-Harbor/flat
  `<task-id>__<trial>/{artifacts,agent}/agent.patch` layout, so an
  un-normalized root no longer fails the preflight. `stet eval run --stitch-rerun` is for narrowed
  no-patch reruns. Stitch reruns preserve superseded flat trial dirs as debug
  evidence and mark them with `superseded_trial.v1.json`; use the referenced
  canonical trial for scored outcomes. Do not tell the user to hand-copy retry
  artifacts unless they explicitly need the legacy manual path.
  Repair runs default to `--workers 1 --command-workers 1 --time-budget 20m`.
  Progress and retryable failures are durable in
  `.stet/repair-patches.v1.json`; rerunning the same command skips cells already
  recorded as validated while their patch and canonical `validation.json`
  digests remain unchanged. Only one repair process may own a run root. Use
  `stet eval status --out <root>` to see current repair activity and the exact
  safe resume command after an interruption.
  When Factory seals a verifier-only successor for the same corpus, use
  `--managed-verifier-authority-successor <dataset>` on the same run root. This
  full arm-by-task mode checksums the authority handoff before mutation,
  preserves the original operation ID/start/deadline, and runs no model or
  grader. It may retain an existing zero-byte patch only as explicit no-solve
  evidence; the successor receipt does not itself authorize a quality outcome.
  If those verifier subprocesses finished but canonical stitch publication
  failed, continue from that exact retained scratch with
  `--managed-verifier-successor-scratch <path>`. This derives only the missing
  canonical cells, executes no verifier or AI call, and writes a checksummed
  zero-execution recovery receipt; do not use it with task, model, test, or
  grader overrides.
  After artifact recovery, use
  `--managed-verifier-successor-reference-only` with the same successor dataset
  to refresh the Factory-sealed base/gold roles. This supported mode runs only
  those 16 verifier roles, retains exact typed argv and API-introduction compile
  evidence, and performs no candidate, model, provider, grader, or holdout call.
  Once that receipt and both candidate arms are complete, run
  `--managed-verifier-successor-finalize`. It accepts no treatment or grader
  overrides, runs the sealed adaptive RewardKit path, keeps treatment,
  contract-synthesis, and grader costs separate, and publishes the diagnostic
  Trial Result last. The original clock remains authoritative, so an expired
  repair is inspect-only.
  When an original-authority managed run has a complete provider-free
  revalidation matrix and no successor handoff, use `stet runs
  finalize-managed-diagnostic --out <root> --dataset <sealed-dataset>
  --original-authority`. It binds the original admission and operation clock,
  runs the same 32-role, contract, and qualified v2 grading gates, and never
  reruns model-under-test agents. An expired operation remains diagnostic and
  cannot gain acceptance credit.
- `stet eval report` is the canonical decision surface over finished artifacts.
- `stet eval status` is the canonical health/check-in surface for active roots.
- For a two-arm comparison, begin with the report's task-paired rows: strict
  functional pass, mechanical agent-test pass, adapted-reference test pass, and
  adaptive functional lower bound. Each arm uses the **same both-applicable
  task IDs**; one-sided `N/A` and unresolved pairs remain explicit, and W/L/T
  counts only resolved pairs. Do not compare independently filtered arm means.
  Then read every task ledger entry (strict, mechanical, adaptive, equivalence,
  quality, and any fresh-test receipt) before calling a winner. Behavioral
  counters are descriptive and report candidate/baseline paired geometric
  ratios with zero and missing pairs exposed rather than smoothed away. For
  task-level interpretation, read `comparison.behavior.baseline` and
  `comparison.behavior.candidate`; these project trajectory provenance,
  verification behavior, patch/test-fixture footprint, timing, and cost without
  assigning a behavioral winner.
- If an otherwise complete root lacks an additive built-in equivalence or
  code-review result, use `stet runs repair-ai-coverage --out <root>
  --model-key <arm> --task-id <id>` and then regenerate `eval status` and
  `eval report`. Repair preserves and verifies the persisted evaluator profile;
  do not supply a different evaluator merely to fill coverage. If the original
  prompt is absent, repair reconstructs it only from receipt-bound task content
  and artifacts; `prompt_reconstruction_failed` is a stop-and-inspect result.
- Stranded patches (quota-interrupted windows): if a root holds non-empty
  `agent.patch` files with no `validation/` behind them, `eval report`/`eval
  status` fail closed (report → `inspect` with a `stranded_patches` block;
  status → not `COMPLETE`) and `eval combine` refuses to merge that source,
  each naming the stranded tasks and pointing at `stet runs repair-patches --out
  <root>`. Run that no-spend recovery before trusting the aggregate; do not
  re-run the model agent.
- Prefer `runs.<model>.decision_metrics.tests.leaderboard_pass_rate` for
  standard model comparison truth.
- `strict_publishable_pass_rate` remains explicit legacy publish gating; do not
  substitute it for leaderboard/model-comparison truth.
- For public leaderboard matrices built after cleaned-patch revalidation, keep
  one shared task denominator across tests, equivalence, review, and footprint;
  do not drop `base_tests_pass_without_patch` tasks unless the whole task has no
  usable patch evidence across arms.
- In `leaderboard/runs.yaml`, use `studies:` for historical or methodology-bound
  comparisons that should appear beside the leaderboard but not be ranked with
  the current cohort. Give same-model snapshots distinct source `key` values so
  old and fresh runs cannot overwrite each other during ingestion.
- `publish.exclusions_by_reason` and compare-level `blocked_runs` explain why a
  result is not cleanly publishable even when task execution mostly finished.
- `decision_metrics.graders.<grader_id>` is the canonical run-level grader
  summary for both built-in and custom graders. Do not scrape per-task
  `validation.json` if the run-level metric is already available.
- Built-in code review now exposes normalized
  `graders.code_review.rubric_scores` in `task_decision.json` (and per-task
  `quality.graders.code_review.rubric_scores` in `task_detail.json`), so review
  dimension names should come from the canonical artifact rather than inferred
  legacy payloads.
- `decision_metrics.graders.graded_equivalence` is a derived 0-4 `score_mean`
  metric projected from the built-in equivalence grader (obligation-attainment
  mean, else outcome fallback). It is additive and never changes the binary
  equivalence grader, gate, or denominators; older runs without the persisted
  metric simply omit it. Backfill it without any LLM calls via
  `stet runs regrade-graders --rederive-only`.
- After discover, build, smoke, or report, tell the user the one next step that
  moves the pipeline forward with keyed options.
- Starter-slice proposals should include `confidence`, coverage gaps, and what
  was excluded.
- When repo-tests-only tasks are in scope, say so explicitly and remind the
  operator that graders are independent evidence with their own eligibility
  replacement for repo test commands.
