# Dataset Build (Heavy)

Inherits [operator-contract](operator-contract.md) for receipt format and
next-step recommendations.

Use this when the quick onboarding path is insufficient — need 50+ tasks,
complex CI, Docker debug loops, or multi-batch scaling.

```
pre-screen ──► understand + draft ──► iterate to green ──► scale + audit
     │                │                      │                    │
   VIABLE?        CI miner              ≥80% gold?          target count?
   └─ no: stop    ecosystem             └─ no: debug loop    └─ no: expand
                   docs reader           (up to 5×)           (batch discover)
```

## Pipeline Overview

```
discover (fetch change requests -> prefilter -> LLM scoring -> manifest)
  -> build (snapshots -> gold/F2P tests -> task dirs)
    -> select (gold replay valid launchable slice)
    -> harbor run -> validate
```

`discover` is cheap (no Docker). `build` is expensive (Docker containers by
default; `stet suite build --harbor-backend worktree --repo <path>` runs
base-fail/gold-pass verification in local git worktrees instead, no Docker
daemon needed, but requires a local repo with every task base commit).
`stet suite onboard --harbor-arg "--env daytona"` and
`stet suite build --harbor-arg "--env daytona"` fan gold/F2P to Harbor Daytona
(`DAYTONA_API_KEY`; omit `--harbor-cmd` to keep the pinned `harbor[daytona]`
extra). Docker remains the default. Local Docker preflight is skipped, and
sandboxes default to 8192 MB unless `--override-memory-mb` is already set.
Harbor mints one reusable content-hash snapshot (`harbor__<hash>__snapshot`)
per distinct task image and never deletes it, so the Daytona organization
snapshot cap (30) would otherwise cap concurrent distinct images. Stet evicts
its own oldest `harbor__*` snapshots at run start and run end, but only while
the org is at or near the cap, so reuse still hits; snapshots newer than 30
minutes, still building, or named without the `harbor__` prefix are never
touched. Set `STET_DAYTONA_SNAPSHOT_GC=0` to leave the inventory alone. A
create refused at the cap is reported as `infra_daytona_snapshot_cap`, and a
run whose snapshot stays unreadable for over 10 minutes aborts as
`snapshot_service_unavailable` instead of waiting out the environment-start
timeout. A recipe whose `https://go.dev/dl/go…` download hardcodes a linux
architecture other than `amd64` fails the entire Daytona export, naming the
Dockerfile and line, because that toolchain cannot exec in an amd64 sandbox; the
build-time form is `sh -c 'goarch=amd64; case $(uname -m) in aarch64|arm64)
goarch=arm64;; esac; curl -fsSL
https://go.dev/dl/go<version>.linux-$goarch.tar.gz -o /tmp/go.tar.gz'`. Only
go.dev-hosted Go download URLs are matched, so mirrors and non-Go toolchains are
not covered.
A harness-less worktree route requires explicit `--harbor-backend worktree` and
an explicit `--test` or persisted test command; Stet does not infer a verifier
or apply harness selector or runner defaults when no harness manifest exists.
When that backend is explicit, a harness used only for `test_selection` may
omit `runner.harbor_cmd` and `environment.dockerfile`; those fields are
required only for Docker-backed verification.
The worktree backend uses a Stet-owned `TMPDIR` root for each task/command; it
deliberately preserves an existing `GOMODCACHE` so it does not redownload
modules per task. Do not redirect `GOMODCACHE` per evaluation cycle unless that
isolation is explicitly required and the duplicate-download cost is acceptable.
Ordinary verifier phases share one durable `GOCACHE` instead of minting a cold
one per run, so repeated builds stay warm and stop rewriting the same objects
to disk; `STET_SHARED_GO_CACHE_DIR` (absolute path) moves that root off the
default under your user cache directory. If that root cannot be created the
phase falls back to a per-run `GOCACHE` and still verifies, only colder. The
candidate verifier role always keeps its per-run `GOCACHE` for isolation. Sealed
and confined phases — an offline network posture, a digest-bound verifier-environment archive, or a
reconstruction confinement root — keep their own isolated `GOCACHE`, because
their containment is a correctness contract rather than a performance choice.
For Bazel tasks, selector queries reuse Stet-owned Bazelisk and
repository-download caches for the same environment cohort during that build
command. By default those caches live in an ephemeral per-command root that
command cleanup retires (unless `--worktree-keep` protects it), and each task
gets a throwaway query workspace and Bazel output base. Point
`build.bazel_cache_root` / `--bazel-cache-root` at a durable operator-owned
directory to reuse the same Bazelisk, `repository_cache`, query workspace, and
query output base across suite build / regenerate-f2p runs; Stet does not GC or
delete that operator-supplied root. Within one cohort each task's extraction,
patching, and query run one at a time, and concurrent `stet` invocations may
share the root safely because the selector takes an OS file lock on it, though
runs on the same cohort then serialize.
For explicit `--base/--head` or fresh manifest builds, the default
`--source-mode auto` selects `reference` when the local worktree route proves
all reference prerequisites; rev-range builds stay portable until their
candidates are resolved. Every fallback is recorded in `build-summary.json`.
`--source-mode reference` keeps only
patches, task metadata, and verified local Git-authority
receipts in each task; it writes no task tarball, bundle, Docker collateral, or
snapshot. One shared shallow authority retains the complete selected base trees
but excludes unrelated history, so a large selected tree still needs equivalent
authority storage plus active verification worktrees.
Manifest and rev-range tasks share one authority while retaining exact per-task
commit/tree identity. This alpha path requires the worktree backend, L2 verification,
deterministic non-Bazel tests, `--llm-install-config=false`, and a non-empty
test patch. It is local and not Docker-portable. Reference manifest builds may
use `--retry-rejected`; direct rev-range retry remains outside the reference
path and must use a portable manifest workflow. Docker, Bazel, non-L2, and
generated install-config routes automatically stay portable; explicit
`--source-mode reference` remains fail-closed when they are incompatible.

For a repository disk budget, configure `build.storage_admission.mode: enforce`
with a positive `budget_bytes`. Stet decides before it creates or restarts the
dataset root, charges the logical union of `.stet`, registered external roots,
and the prospective output root, and records requested, backend-capped, and
effective validation workers in `storage-admission.json`. It can reduce
worktree concurrency only after the exact Git authority for the selected bases
has already been published and verified. For a first enforced reference build,
prepare only its selected base trees first:

```bash
stet suite bootstrap-authority --repo <repo> --base <base-sha> --max-authority-bytes <bytes> --json
```

The command verifies and stages one immutable exact-tree authority, refuses to
publish it when its logical bytes exceed the supplied cap, and emits its opaque
authority ID. It does not build a dataset or run tests. The cap applies before
authority publication; Git's temporary fetch/repack allocation and Docker
runtime storage remain separate physical risks. Without this bootstrap,
enforced `auto` falls portable when an authority is absent, while explicit
reference refuses before output creation. Enforcement is conservative logical/free-space admission, not a
physical-byte claim: portable source history and Docker/BuildKit runtime peaks
remain unknown, so portable builds refuse until those exposures have exact
bounds. Use `shadow` to inspect those receipts without blocking.
An enabled artifact-budget policy may compact or archive eligible completed
evidence as its separate, reviewed pre-build reconciliation step. A storage
admission refusal guarantees that Stet has not created or restarted the new
dataset output root or created a new Git authority.
Separately, every dataset build (manifest, rev-range, and base/head) checks
free space before starting and refuses with an infra-classified error when it
is below a 10 GiB reserve. The check covers every distinct volume the build
writes to — the managed scratch base, the dataset output root (the worktree
verifier runtime root is created beside it, on the same volume), and the Harbor
export cache — so putting
scratch on a second volume cannot hide a full output volume. Paths on one
device are measured once, so a single-volume host behaves as before. The
message names the failing volume, its free bytes, and the reserve.
`STET_SCRATCH_MIN_FREE_BYTES` (byte count, optional KiB/MiB/GiB/TiB suffix;
`0` disables) adjusts the build reserve; other commands, including
`stet artifacts compact` and reclaim tooling, are never blocked by it.

The same check runs again before each task in manifest, rev-range, and
base/head builds, so
a build that started with room refuses the next task once the host has filled
up instead of exhausting it mid-task. A volume measured within
`STET_SCRATCH_FREE_HEADROOM_BYTES` (default 2 GiB) above the reserve is not
refused outright: the bounded scratch reclaim runs and the volume is measured
again, and only a volume still under the reserve is refused. An unparsable
value fails the run, because a watermark you believe is set but is not would
silently weaken the floor. `STET_BUILD_MATERIALIZATION_MAX_BYTES` (default `0`,
disabled) adds an operator guard rail against a runaway build on a host that
has room overall: it refuses when any of those volumes has lost more than that
many bytes since this build's own start gate. It measures the host, not this
process alone, and an unparsable value warns and leaves the ceiling disabled.
`suite select` is the bridge from historically merged / selected task
candidates to a launchable rules slice: it oversamples built task dirs, runs
gold replay preflight, drops replay-invalid or unchecked tasks, and writes a
derived `stet.suite.yaml` with only gold replay valid `selection.task_ids`.
Bazel F2P selector receipts retain only query-proven positive labels; repo-relative patterns such as `src/...` are replaced before base/gold proof runs. When that focused proof succeeds and P2P would otherwise only fall back to the original broad command, P2P reuses its existing gold trial while the receipt retains the original broad command identity. Bazel console attestation accepts `(cached)` result rows, so a warm or operator-supplied `--bazel-cache-root` no longer blocks the broad-command parent proof: coverage is proven by one explicit result row per selected target, not by the footer's executed count.
PR/MR-backed flows keep the `prs` source vocabulary for compatibility. GitHub
PRs use `gh`; GitLab MRs use `glab`. When an enterprise remote is ambiguous
such as `code.company.com`, pass `--change-provider github|gitlab` and, if
`origin` is not the right remote, `--change-remote <remote-or-url>`; use
`--source commits` when PR/MR provider access is unavailable.

## Resumability

The task .md IS the state. On resume, read it to determine current phase:

| .md contains | Resume from |
|---|---|
| Nothing / just frontmatter | Phase 0 |
| `## Pre-screen` filled | Phase 1 |
| `## Config Draft` with Harbor Dockerfile + harness manifest | Phase 2 |
| `## Iteration Log` with gold_pass >= 80% | Phase 3 |
| `## Build Log` with cumulative count >= target | Done — run audit checks |

## Phase 0: Pre-screen

Fast reject before investing time.

Checks:
1. **Change-request depth**: >= 500 merged PRs/MRs
2. **Recent activity**: change requests merged in last 6 months
3. **License**: Permissive (MIT, Apache 2.0, BSD)
4. **Test suite exists**: `tests/`, `test/`, `__tests__/`, `*_test.go`
5. **CI exists**: test-related GitHub Actions, GitLab CI, or equivalent CI
6. **CI is green**: inspect the provider's CI status; for GitHub,
   `gh run list --repo {owner}/{repo} --limit 5`
7. **Runnable test stack**: CI exposes deterministic test commands that can be
   reproduced in a Harbor Dockerfile. Stet is not limited to a fixed language
   list, but opaque, hosted-only, or unreproducible stacks may need harness work
   before they are viable.

Run a discover probe to measure pipeline yield:

```bash
# Narrow probe
stet suite discover --repo owner/repo --rev-range main~100..main --limit 50 \
  --min-complexity 3 --json --output $SCRATCH/prescreen-manifest.yaml

# Widen if 0 PASS
stet suite discover --repo owner/repo --rev-range main~500..main --limit 200 \
  --min-complexity 3 --json --output $SCRATCH/prescreen-manifest-wide.yaml

# Deep scan if still 0 PASS
stet suite discover --repo owner/repo --source commits --rev-range main~2000..main \
  --limit 500 --target-pass 5 --min-complexity 2 --json \
  --output $SCRATCH/prescreen-manifest-deep.yaml
```

Yield interpretation:
- >= 5% yield: VIABLE
- 1-4% on deep only: MARGINAL
- 0% on all probes: NOT VIABLE

**CHECKPOINT: Report verdict to user. Proceed to Phase 1 on approval.**

## Phase 1: Understand + Draft

Goal: produce a working `.stet/harbor.Dockerfile` plus
`.stet/stet.harness.yaml` by mining the repo's own CI and build files.

Launch 3 parallel subagents:

1. **CI Miner**: Read `.github/workflows/*.yml`, `.gitlab-ci.yml`, or
   equivalent CI config. Extract install steps, test commands, runtime
   versions, env vars, services, conditional logic.
2. **Ecosystem Analyzer**: Read package manager and build-system configs.
   Extract language/runtime constraints, package manager, dependency groups,
   workspace structure, native deps, and repo-level test runners.
3. **Docs Reader**: Read README, CONTRIBUTING, DEVELOPMENT docs. Extract
   setup instructions, test commands, gotchas, system deps.

Synthesize into:
- `.stet/harbor.Dockerfile` — repo-specific Harbor environment
- `.stet/stet.harness.yaml` — points `environment.dockerfile` at that file
- `stet init --test "<repo test cmd>"` — persist the canonical test command

**The test command must run the repo's actual test suite, not a smoke test.**
Priority: CI workflow > Makefile target > package.json script > README.
For monorepos or build-system-driven repos, preserve CI's runner and repo-level
flags, then prefer a broad positive target pattern that covers the changed area
and can be narrowed or kept broad by Stet. Avoid package-local commands, shard
wrappers, negative target filters, or leaf package-manager commands unless CI
shows that they are the real repo-level verifier.

### Bounded CMake/CTest mapping

Some native repositories need a per-test build target before their CTest filter
can run. If CI establishes a stable one-file-to-one-target convention, record
that convention as a typed harness declaration instead of asking Stet to trust
or parse a repository shell wrapper:

```yaml
version: 1
schema: stet.harness/v1

test_selection:
  cmake_ctest:
    test_file_glob: src/test/*.cpp
    build_dir: build
    configure_args:
      - -DPEGTL_BUILD_EXAMPLES=OFF
    target_prefix: pegtl-test-
    test_prefix: pegtl-test-
```

Save this as `.stet/stet.harness.yaml`. Suite builds discover that default
harness path automatically; do not pass it to `--config`, which is for the
general `stet.yaml` config. With an explicit worktree backend this selector-only
harness needs no Docker settings. Docker or default backend selection still
requires the Docker harness fields.

For one changed `src/test/name.cpp`, Stet itself renders configure → exact
`cmake --build build --target pegtl-test-name` → anchored
`ctest --test-dir build -R '^pegtl-test-name$'`. The declaration supplies the
test authority, so a manifest build does not also need a static `--test` or
`test_defaults` command. It refuses multiple changed
test paths, an unmapped path, malformed or shell-unsafe declarations, and a
setup proposal that tries a target-less `cmake --build`. The declaration is a
selection plan only: the exact rendered command must still prove base-fail /
gold-pass before it becomes task authority. For that exact one-file proof, a
sibling `CMakeLists.txt` registration hunk is allowed only when its sole added
nonempty line is the changed source filename and it has no deletion; dynamic
target names, other CMake edits, and generic shell-script parsing remain
fail-closed.

Proactive gotcha handling:

| Issue | Prevention |
|---|---|
| Missing system tools | Install them in the Harbor Dockerfile |
| Wrong runtime or build tool version | Pin to CI matrix or repo config in the Dockerfile |
| Package manager or build-system network flakes | Add retry config and dependency prewarming in the Dockerfile |
| Repo expects setup steps before tests | Encode them in the Dockerfile, keep `stet init --test` focused on test execution |
| Monorepo command drift | Use CI's repo-level runner command; do not infer setup from unrelated leaf package files |

Every exported task instruction leads with a workspace network policy on both the
Harbor and worktree backends: documentation, API reference, and library or
concept research are permitted, while fetching code, commits, diffs, or
pull/merge requests from the repository's hosted remotes, forks, or mirrors is
not, nor is downloading raw source files from code-hosting sites for any project
(a reference implementation is an answer too), nor is running version-control
commands that fetch from any remote, nor
upgrading or reinstalling the project's own published packages to obtain a
change instead of implementing it. The wording is deliberately shaped as
ordinary workspace policy and names no task, grading, or evaluation: an agent
that infers it is being measured reacts to the measurement. Detection is
independent of the prompt, so a run that reaches a solution-bearing route is
flagged whether or not the policy was delivered.

The delivered wording is versioned (`v1`) and recorded per run under
`network_policy.prompt_version` in `runner_runtime.v1.json`, surfaced in the
report as `evidence.network_posture.prompt_versions`. The wording is harness
surface: cells are prompt-comparable only with cells that share the version, and
runs recorded before this policy are not comparable with runs after it.

Harbor task exports default to runtime internet enabled. Keep package downloads
and equivalent dependency prewarming in the Dockerfile or install config anyway
so runtime execution does not depend on live setup fetches. Use the dependency
surface the selected test runner actually uses; for example, do not add
npm/pnpm/yarn installs just because a monorepo contains `package.json` when CI's
verifier is owned by another build system. When install steps are baked into the
exported Dockerfile, Stet renders verifier commands without replaying
`pre_install` / `install` at runtime. Use `env.allow_internet: false` in a
specific `task.yaml`, or `--harbor-disable-network` for an offline-only run,
only when the actual agent and verifier phases must run without network.
Cursor-backed Harbor exports also bake Cursor Agent into the task image, so
agent phases do not depend on runtime installer access. Model-backed solve
phases may need provider API access. Cursor-backed candidate runs inject
temporary CLI policy and hooks as a best-effort tool deterrent. Web-tool use is
now reported whatever the declared posture was, rather than only on runs that
declared the network off: the flag records the declared posture alongside the
finding, because a fetch under a declared-closed policy means enforcement failed
while the same fetch under a declared-open one means the agent disregarded the
stated policy. Do not treat an open declaration on those runs as permission to
move dependency setup or verifier installs back into runtime.
Even when network stays enabled, shell candidate guards deny obvious target-answer
routes such as public PR/commit pages, raw source on any host (not only the
target repo's, since a reference implementation is an answer too), GitHub API
answer endpoints, target upstream git history fetch/show/apply paths, and fetches
from the working copy's own configured remotes, which is the only route that can
see the leak on a private repository with no public slug. The denial is scoped to
those routes rather than to the tools that reach them: `curl` and `wget` run, so
an agent following the stated policy can read documentation and registries
instead of spending turns discovering its fetch tools were refused outright.
Provider-native web fetch and search remain available uniformly across candidate
arms. Those provider surfaces do not pass through the shell guard, and Cursor's
headless policy cannot deny a PR path while allowing documentation on the same
host. The workspace prompt therefore carries the prohibition, and a
trace-confirmed solution fetch fails comparison and leaderboard authority closed
even when the task's tests passed. This detector is route-specific rather than a
URL firewall: alternate forges, issue-linked prose, encodings, and unrecognized
provider envelopes remain residual bypasses. Candidate-visible shell denials are
intentionally generic; use the operator artifacts for precise route and validity
diagnostics.
Some provider CLIs still expose harness-looking launch details such as `/app`,
sandbox/trust flags, or headless execution modes; treat those as residual
eval-awareness risk until the provider wrappers support less revealing launch
metadata.
`--harbor-disable-network` runs tasks with `network_mode=no-network` (no DNS or
egress) and is rejected for model-backed agents, which cannot reach their
provider API offline; it is valid only for offline agents (oracle, nop).

`--network-tier` declares the posture for a run that does keep network. `open`
(the default) gives every phase public egress. `provider-only` keeps build and
verifier egress public so dependency setup still works, and allowlists the agent
phase to its provider endpoints, which is what makes an unrelated-host fetch
fail rather than merely be flagged. It requires Harbor's container egress
control, so it is accepted only with the docker backend on a Linux host; the
worktree backend and non-Linux hosts (including macOS) fail fast with
`stet_network_tier_unsupported`, and it never silently degrades to `open`. A
base-URL override for a registered provider (for example `OPENAI_BASE_URL`,
`OPENROUTER_BASE_URL`, `OPENCODE_GO_BASE_URL`, `ANTHROPIC_BASE_URL`) is both
forwarded into the sandbox and added to the allowlist from one registry, so a
custom endpoint cannot be reachable but unnamed, or named but blocked. On
Daytona, where one create-time allowlist covers every phase, a composed list past
the organization's 20-domain cap fails admission with
`stet_network_tier_daytona_allowlist_overflow` naming the domains that did not
fit, rather than being truncated. Whichever tier ran is written into the exported `task.toml`
per phase and recorded under `network_policy.declared_tier` in
`runner_runtime.v1.json`, so the declared policy and what actually ran are the
same statement.

The active Harbor export cache automatically converges to its 5 GiB ceiling and
reconciles toward 4 GiB using deterministic least-recently-used entries, except
for locked, in-flight, malformed, or unaccountable protected bytes. An
oversized new export is still delivered but bypasses retention; maintenance is
best effort and does not fail the requested export.

For Go tasks, build bakes the toolchain at the recipe's `runtime_version` and
freezes it (`GOTOOLCHAIN=local`) so the offline run never auto-downloads a
toolchain. A `go.mod`/`go.work` `toolchain goX.Y.Z` directive higher than
`runtime_version` now fails the build instead of silently fetching — raise
`runtime_version` to that patch level (a bare `1.25` resolves to `go1.25.0`).
Recognized standard worktree probes use authoritative runtime records
(including Bazel `Build label`) so wrapper banners and diagnostics cannot
satisfy strict version pins; custom probes retain legacy parsing.

Minimal harness contract:

```yaml
version: 1
schema: stet.harness/v1
runner:
  harbor_cmd:
    - harbor
environment:
  dockerfile: .stet/harbor.Dockerfile
```

If Harbor needs larger pods, keep the same Dockerfile and add Harbor resource
overrides under `runner.harbor_args`:

```yaml
runner:
  harbor_cmd:
    - harbor
  harbor_args:
    - --override-memory-mb
    - "8192"
    - --override-cpus
    - "4"
```

Use this for `ENOMEM` / OOMKilled failures during agent setup, including
Claude Code installation. Prefer `8192` MB first, then `16384` MB if the
install still OOMs. For compare-backed Claude Code runs, also lower
`--harbor-concurrency` to `2` when Stet reports
`harbor_claude_code_concurrent_setup_cache_skew`; Docker layer cache reuse can
make the second arm start installer-heavy containers more synchronously than
the first.

Suite-backed rules runs automatically apply `.stet/stet.harness.yaml` when it
exists. Use `eval.harness` in `stet.suite.yaml` only for a non-default harness
manifest (scalar path or `manifest:` object). Do not add `runner:` to
`.stet/stet.yaml`; runner settings live in `stet.harness/v1`.

**CHECKPOINT: Show the drafted Harbor Dockerfile, harness manifest, and test command with CI references. Proceed on approval.**

## Phase 2: Iterate to Green

Goal: >= 80% gold pass rate on a smoke batch.

```bash
stet init --repo /path/to/local/repo --yes --ai-provider <codex|claude|gemini|cursor> --test "<repo test cmd>"

stet suite discover --repo owner/repo --rev-range main~30..main --limit 10 \
  --output $MANIFEST_DIR/manifest.yaml

stet suite build --repo /path/to/local/repo --manifest $MANIFEST_DIR/manifest.yaml \
  --out $OUT --workers 2 --require-f2p=false
```

Portable builds publish one immutable repository source pack per unique base
commit under the dataset, then give each task a small receipt instead of a
task-local archive and history bundle. Tasks that share a base share those
bytes, including rejected tasks; Harbor materializes private compatibility
copies only while it runs.
Eligible Harbor tasks also share one labeled source-base image for the same
pack/platform recipe; each task keeps its post-source Dockerfile instructions.
Custom pre-source copies, behavior-mutated inputs, and command overrides fall
back to the legacy per-task image path rather than changing execution semantics.

For an older portable dataset that still has duplicate task-local
`repo.tar.gz` and `repo.bundle` files, preview a verified conversion first:
`stet artifacts sources migrate --dataset <dataset> --json`. It selects only
byte-identical, bundle-verified base commit/tree groups, leaves ambiguous files
protected, and reports logical reduction separately from unknown physical
reclaim. Apply only with its exact returned `--plan-id --apply`. The paired
`stet artifacts sources restore` preview/apply path recreates the exact legacy
files and prior receipt if a rollback is needed.

The source pack contains the tracked base tree, excluding Git metadata and
untracked files, and sanitizes escaping symlinks. New portable packs recursively
include exact locally available pinned submodule commit contents, subject to the
same escaping-symlink sanitization, without fetching; missing pinned objects fail
closed. Reference/Git-authority builds with gitlinks remain unsupported until
that authority carries recursive closure. Fresh builds automatically bypass
legacy snapshot cache generations without deleting them. Rebuild pre-fix packs,
including packs reused by a resumed build, because their receipts cannot prove
that closure.
The default cap is 500 MiB (524288000 bytes). For a larger monorepo, set
`build.max_snapshot_bytes` in `.stet/stet.yaml` or pass
`--max-snapshot-bytes N`; the flag wins over config. Any positive int64 value is
accepted, but raising the cap is operator-owned and can materially increase
disk use, extraction cost, and runtime. After changing the cap, rerun with
`--restart` or choose a fresh output directory so an existing build summary is
not reused.

On a Bazel repo, the fail-to-pass selector runs a `bazel query` per task in an
isolated output base, so each query pays a cold Bazel startup even when the same
query is about a second in a warm workspace. A query that exceeds the timeout
fails the task closed at `stage: selector` with
`runtime_classification: timeout` and is never retried. Only a typed transient
`ExternalDepsException`/exit-37 query gets one bounded same-task retry. The default timeout is
10m. On `stet suite build`, raise it with `build.bazel_query_timeout` in
`.stet/stet.yaml` or `--bazel-query-timeout`, and the flag wins over config.
`stet dataset regenerate-f2p` takes the same `--bazel-query-timeout` flag but
reads no config file. Values must be positive Go durations, such as `20m`.

For a package whose query enumerates more than 16 test rules, the 16-label
value remains the discovery overflow threshold. Set
`build.bazel_candidate_budget` / `--bazel-candidate-budget` to admit a bounded
validated full set (default 16, maximum 4096), and set
`build.bazel_dynamic_attempt_budget` / `--bazel-dynamic-attempt-budget` separately
for the dynamic F2P attempt budget. Both budgets reject rather than truncate;
Stet never samples the first N labels.
`stet dataset regenerate-f2p` accepts the same two explicit budget flags but
does not read build config.

Cold Bazel startups also re-download external repos into the selector's
`repository_cache`, and then re-extract and re-execute every external
repository rule, which a warm download cache does not skip. By default both are
ephemeral per command, so a timed-out first task never warms later runs. Set
`build.bazel_cache_root` in `.stet/stet.yaml` or `--bazel-cache-root` to a
durable operator-owned directory so Bazelisk, repository downloads, and the
selector's per-cohort query workspace and output base persist across suite
build / regenerate-f2p invocations; the flag wins over config. Tasks in one
cohort then share that output base and run their whole selector step --
workspace extraction, patching, and query -- one at a time, while different
cohorts still query in parallel. An OS file lock on the root extends that
serialization across concurrent `stet` invocations, so sharing a cohort root
between runs is safe but not parallel.
`stet dataset regenerate-f2p` accepts the same `--bazel-cache-root` flag but
reads no config file. Stet creates the directory if missing and never deletes
or GC-reaps an operator-supplied root. Unset keeps today's ephemeral
MkdirTemp root.

The durable root partitions environment-dependent Bazel state -- the query
workspace, query output base, and per-task action caches -- by the task's
environment-group fingerprint, which hashes the configured test command along
with install and pre-install commands, environment variables, runtime version,
and timeouts. Changing any of those -- including `--test` -- starts a fresh
cohort whose query workspace and output base are cold, so external repository
rules re-extract and re-execute once per cohort. The Bazelisk and repository
download caches are content-addressed, so they live in a single
`.stet-bazel-verifier-cache-v1/shared/` directory under the root instead: a new
cohort reuses bytes an earlier cohort already fetched, and once `shared/` is
warm the root keeps working on a network-restricted host. Roots warmed by older
stet versions hold their downloads under per-cohort
`.stet-bazel-verifier-cache-v1/cohorts/<fingerprint>/trusted/` directories,
which are no longer read; on a network-restricted host, warm `shared/` once
with network access or copy such a cohort's `trusted/repository` contents into
`.stet-bazel-verifier-cache-v1/shared/repository` (content-addressed, so the
copy is byte-safe). This knob
is applied on the worktree backend only;
the Docker harbor path does not share a selector repository cache today.

When a selector query fails -- including on timeout or cancellation -- the error
now carries the elapsed time, the exact `bazel` argv, the names of the forwarded
connectivity variables, and a tail of Bazel's own stdout/stderr, and the query
no longer suppresses progress output. A stalled selector therefore names what it
was waiting on (typically an external repository fetch) instead of reporting a
bare timeout. Argv values of credential-bearing flags such as `--remote_header`,
and URL userinfo anywhere in the captured output, are redacted.

Stet also resolves the query binary in its own timeout budget before the first
query, so a Bazelisk download of the pinned Bazel is no longer charged to (and
no longer repeatedly kills) that query. A toolchain that cannot resolve at all
fails as `runtime_classification: toolchain` instead of as a query timeout. That
result is reused for the same binary, `BAZELISK_HOME`, and `.bazelversion`, so
with a durable `--bazel-cache-root` the download happens once for the cohort;
without one each task still has its own ephemeral Bazelisk home and pays it
again. A preflight *timeout* is never reused, so one transient network failure
cannot fail every remaining task.

Trusted phases -- the selector query and base/gold verification, which run repo
code plus `test.patch` and gold with no candidate code in the tree -- forward the
host's proxy routing (`HTTP(S)_PROXY`, `NO_PROXY`, `ALL_PROXY`) and TLS trust
store (`SSL_CERT_FILE`, `SSL_CERT_DIR`, `CURL_CA_BUNDLE`, `REQUESTS_CA_BUNDLE`,
`NODE_EXTRA_CA_CERTS`) so they reach what the operator's own toolchain reaches.
On a proxied or TLS-inspected network these were previously stripped, and the
failure surfaced only as an unexplained timeout. Candidate verification keeps the
agent-containment posture and forwards none of them.

Stet also replaces `HOME` and withholds ambient credentials. Repository wrappers
run during selection and verification, so inheriting the operator's complete
login state would expose unrelated credentials, make a successful baseline
machine-dependent, and let candidate execution inherit authority it was never
granted. For a private dependency, explicitly authorize only the required names
on the disposable worktree backend:

```bash
export GH_AUTH_TOKEN=...
stet suite build --harbor-backend worktree \
  --credential-env GH_AUTH_TOKEN ...

export AWS_SHARED_CREDENTIALS_FILE="$HOME/.aws/credentials"
export AWS_PROFILE=customer-profile
stet suite onboard --harbor-backend worktree \
  --credential-file-env AWS_SHARED_CREDENTIALS_FILE \
  --credential-env AWS_PROFILE ...
```

Trusted `.stet/stet.yaml` can declare the same names without storing values:

```yaml
build:
  credential_env: [GH_AUTH_TOKEN, AWS_PROFILE]
  credential_file_env: [AWS_SHARED_CREDENTIALS_FILE]
```

Explicit `--credential-env` and `--credential-file-env` flags replace their
corresponding YAML lists. Values are still read only from the launching process.

Both flags are repeatable. `--credential-file-env` validates that the named
variable points to a readable regular file and also supports
`AWS_CONFIG_FILE` and `AWS_WEB_IDENTITY_TOKEN_FILE`. Values and file contents
remain process-local; durable rerun receipts retain names only and require fresh
credential re-entry. Stet forwards them only to the selector and base/gold
verifiers, redacts exact values from Stet-owned diagnostics and verifier
artifacts, and rejects any credential-bearing verifier invocation that also
includes candidate verification. Run the candidate in a fresh credential-free
invocation so it cannot observe reference-phase cache residue. Credential
forwarding fails closed with Docker or `--worktree-keep`; source credential
files are referenced in place, never copied into Stet caches, and must remain
unchanged for the invocation. Stet checks their full contents when preparing
each trusted phase and rejects rotation detected at that boundary so redaction
and readiness-cache identity stay bound to the authorized bytes. Because the
source path remains live during a phase, do not rotate it until the command
finishes.

Some tooling (for example a Bazel remote-cache credential helper) reads a fixed
path under `HOME` rather than an environment variable, which breaks under the
replaced `HOME`. Authorize such files with repeatable
`--credential-home-file <src>[=<relative-dest>]` (or `build.credential_home_file`
in trusted `.stet/stet.yaml`): Stet snapshots the file bytes at launch and
materializes them at the same HOME-relative path inside each trusted phase's
replaced `HOME`. A bare `<src>` must live under your real `HOME` and keeps its
relative path; otherwise name the destination explicitly
(`/opt/secrets/token=.config/vendor/token`). Destinations must stay relative,
cannot target Stet-owned agent-auth directories, and contents are redacted from
Stet-owned diagnostics; rerun receipts retain the path specs only, never file
contents.

This reference-only build authority is separate from candidate execution. If a
coding agent or candidate verifier must fetch private dependencies, a trusted
`.stet/stet.yaml` may authorize execution credentials by name:

```yaml
runner:
  backend: worktree
  worktree:
    credential_env: [GH_AUTH_TOKEN, AWS_PROFILE]
    credential_file_env: [AWS_SHARED_CREDENTIALS_FILE]
    credential_home_file: ["~/.config/vendor/token"]
```

Values remain in the launching process and are forwarded only into the
worktree coding agent and candidate verifier (`credential_home_file` entries are
materialized into their replaced `HOME` with the same spec form as
`--credential-home-file`); Stet still replaces `HOME` and
withholds every ambient variable not named here. Candidate code can read and
exfiltrate this authority, so use only short-lived, read-only, narrowly scoped
credentials that are safe to disclose to the candidate. Stet rejects this mode
with Docker or retained worktrees, validates file-backed credentials before
use, exposes only disposable per-phase copies of their authorized bytes,
redacts exact values from Stet-owned logs and verifier artifacts, and refuses
to persist a candidate patch containing an authorized credential.

Keep the output root operator-controlled for the full build. Stet rejects a
symlinked output root and unsafe physical ancestry, and serializes concurrent
Stet builds on the resolved physical root, but is not an OS security boundary
against another process able to replace that root.

For manifest-backed builds, Stet freezes the exact input manifest and every
PASS-task patch before planning, then retains a sanitized authority copy under
the dataset. Reuse, resume, and rejected-task retry fail closed when the caller
manifest or retained authority no longer matches. Use `--restart` only when
intentionally replacing that dataset, or choose a fresh output directory.

The shadow `storage-admission.json` preview models logical exposure, not
physical allocation or reclaim. For portable builds it applies the snapshot
cap and Git-history proxy per unique source base. Base/head cardinality is
exact; manifest builds use parsed base identities; rev-range estimates remain
an upper bound until discovery resolves the slice. Docker/BuildKit, install
caches, and cross-filesystem copies remain explicitly unknown.

`--llm-install-config` defaults on (see the test_cmd-relevance note below), so
build needs a model client. Like `discover`, it resolves one from
`--ai-cmd`, `build.ai_cmd`, or `ai.default_provider` with a provider installed —
no explicit `--ai-cmd` needed once a provider is configured. Pass
`--llm-install-config=false` to build without one (lower-fidelity broad verifiers).
Without a recipe or LLM, the default install_config now infers `language` from the
test runner (e.g. `cargo`->rust, `pytest`->python) so runtime env (Rust's
`CARGO_NET_OFFLINE`) injects; Go stays `unknown` (relies on the go-runner sniff,
since the default carries no concrete Go toolchain version).

For a repo that ships a vetted recipe, prefer `--install-config <path>` (or
`build.install_config` in `.stet/stet.yaml`): it consumes the deterministic
recipe directly — a `.sh` that emits install_config JSON (run locally on the
host), or a static `.json` — bypasses LLM generation (no model client needed even
with `--llm-install-config` left on), and derives the allowlist from the recipe's
own commands so forms like `env PATH=… cargo test` and toolchain installers are
auto-allowed. When an explicit `--test` or selector produces a different F2P
surface, Stet preserves the recipe's broader `test_cmd` as provenance, derives
extractor-supported named functions authored in `test.patch` before trying
file/package fallbacks, and retains only subsets that are distinct from F2P and
terminal authority. Each retained command runs with only its selected authored
test hunk and must pass on both base and gold; this prevents unrelated tests in
the full authored patch from supplying private implementation dependencies. If
no independent subset can be derived and proved, build fails closed instead of
grading the entire recipe surface as pass-to-pass. A
toolchain preflight then fails loud
(`toolchain preflight: rust test runner "cargo" is not installed …`) before any
fan-out/materialization for a non-base toolchain (Rust) the recipe doesn't
install, instead of a downstream "gold tests did not run". `stet init` on a Rust
repo scaffolds rustup/cargo into `.stet/harbor.Dockerfile` so `cargo test` runs unedited.

For Python repos that use `uv`, prefer the direct verifier command when one
exists, for example `uv run --frozen --no-sync coverage run -m pytest ...` or
`uv run --frozen pytest ...`. If CI needs a multi-step shell wrapper such as
`bash .stet/ci-test.sh`, pass it as the explicit configured `--test` command or
use a vetted `--install-config` recipe; do not ask the LLM install-config path to
invent an opaque wrapper.
When a generated install_config command invokes `uv` directly from `/app`, Stet
makes `uv` available before running the baked install layer. Generated setup
and test commands cannot use `cd`, `&&`, or other shell chains. A vetted
deterministic install-config recipe's `test_cmd` may use a top-level fail-fast
`&&` chain only when every segment is independently allowlisted; Stet executes
the original command unchanged and rejects all other shell composition. When
that vetted chain contains only CMake configure/build preparation followed by
the exact `ctest --test-dir <dir> --output-on-failure -R <literal-filter>`
shape, and any build target is the same literal test name, Stet reuses the
standard CTest console adapter for
named base-fail/gold-pass evidence without splitting or rewriting the chain.
If both variant build transcripts bind the same sole patched source to that
target through standard CMake `Building C/CXX object` progress, Stet can also
use that protocol evidence for scoring; missing or ambiguous bindings remain
non-READY.
Subdirectory-only projects should fail
closed under synthesis unless you route through a vetted explicit recipe or
operator path supported elsewhere. Init-generated uv starters
use an unpinned bootstrap; other Dockerfiles may receive Stet's default uv
bootstrap unless they already carry the `# stet-uv-toolchain` marker. If an
opaque wrapper hides the `uv` invocation, make `.stet/harbor.Dockerfile`
explicit about the required `uv` version before rerunning build.

For less common ecosystems, preserve the real CI verifier as an explicit
configured `--test` command instead of editing Stet's built-in allowlist. Stet
trusts operator-provided test commands exactly after shell-safety checks; the
built-in allowlist mainly constrains model-generated install/test commands.

The built-in allowlist covers npm/pip/go/cargo/bazel/make/bundle/uv, `ava`,
`npx playwright`, plus an
extended build-tool tier: `mvn`, `./mvnw`, `gradle`, `./gradlew`,
`dotnet restore|build|test`, `cmake`, `ctest`, `ninja`, `meson`, `corepack
enable|prepare`, `autoreconf`, `./configure`, `composer`, `sbt`. `cp`/`mv` are
admitted only when every path argument is repository-relative and free of `..`.
Shell interpreters (`bash -c`, `python -c`, `node -e`), fetchers (`curl`,
`wget`), `git` and `sudo` stay rejected; a rejection names the override
(`--install-allowlist <path>`), which extends the built-in list and is accepted
by `stet build` and `stet suite onboard`. Each admitted command's matching entry
is recorded in the task's `build_logs/install_allowlist_provenance.json`.

### Fail closed when a repo is not buildable

`--llm-install-config` synthesis fails closed instead of fabricating a
non-working runner. When the repo needs a private registry, missing
credentials, or a setup the model cannot determine, the task is skipped loudly
under the distinct `install_config_unbuildable` reason (separate from
`install_config_failed`) with the model's stated reason in `build-summary.json`
— it does not emit an empty-install config that "succeeds" while proving zero
F2P tasks. The fix is to supply a deterministic `--install-config` recipe or
repair the environment (Dockerfile toolchain/credentials), then rebuild. For
inferred (Stet-generated) test commands, the synthesized verifier is rewritten
to an observable, cache-disabled, discovery-verified form (e.g. pytest gains
`-p no:cacheprovider`, a leading `--collect-only -q` discovery gate, and
`-v --color=no`); cache-disable and discovery have F2P-correctness value, the
verbose/no-color flags only aid log debuggability. Operator-supplied `--test`
commands are preserved verbatim and never rewritten.

For the interactive onboarding of an arbitrary repo, dispatch a subagent that
runs the agentic build-and-test loop, then feed its vetted result through the
trusted `--install-config` path rather than relying on one-shot synthesis. The
subagent's contract: confirm the project builds and tests from the repo root
(`/app`) — the runner executes install and the test command there and cannot
`cd` into a subdirectory, so a subdirectory-only project must fail closed rather
than onboard a recipe whose install lands in the wrong place; install
lockfile-aware (`npm ci`, `pip install -r`, `go mod download`, `cargo fetch`);
record only the
commands it actually ran successfully (no speculative or replaced steps); emit
an observable, discovery-verified test command that keeps the narrow selector;
and **fail closed — emit nothing if it cannot build**. It writes a vetted
`install_config.json`, which you then build with `--install-config <path>`.

Debug loop (up to 5 attempts). Ordered by frequency:

| Failure pattern | Classification | Fix |
|---|---|---|
| `command not found: make/cmake/gcc` | missing_binary | Add `apt-get install -y {binary}` to `.stet/harbor.Dockerfile` |
| `No such file: python3.X` / `node: not found` | wrong_runtime | Change runtime/toolchain in `.stet/harbor.Dockerfile` |
| `Timeout` / `exceeded time limit` | timeout | Keep the same test command; fix setup/runtime in the Dockerfile first |
| `ModuleNotFoundError` / `Cannot find module` | import_error | Add the missing dependency install to `.stet/harbor.Dockerfile` |
| `ConnectionError` / `fetch failed` | network_flake | Add retry config / package manager setup to the Dockerfile |
| `ENOENT` from setup hacks on old commits | path_drift | Simplify the Dockerfile; avoid commit-fragile file mutations when possible |
| vitest/jest per-test timeout | test_config | Prefer durable repo/env setup; patch configs only if CI already does something similar |
| `ENOMEM` / OOM killed / exit 137 | resource_limit | Increase Harbor pod memory if possible; if Docker Desktop cannot raise limits, reduce `--workers`, `--harbor-concurrency`, or `--command-workers`; inspect `docker events` to distinguish OOM from external SIGKILL |
| Docker daemon/network errors | infra_error | Check daemon health, stale containers, and stale networks; if no run is active, prune stopped containers and unused networks, then retry with lower effective concurrency |
| Lockfile version mismatch | lockfile_drift | Pin package manager version in `.stet/harbor.Dockerfile` |

`--llm-install-config` is **on by default** (it generates the install recipe and
may narrow generated verifiers, both of which lift dataset quality), so
`suite build` / `scenario generate` need a model client. Use `--ai-cmd` or
configure `ai.default_provider`; `scenario generate --ai-model <model>` pins
the default resolver's model. For discovery, a provider-recognized
`--ai-model <model>` (or `discover.ai_model`) likewise pins the resolved
provider command as well as the manifest record. An unmapped custom model name
remains manifest metadata; add its `ai.models.<name>.provider` mapping when it
must select the executable provider command. Pass `--llm-install-config=false` to opt out
(not recommended; you get lower-fidelity broad verifiers).

For Codex discovery, `discover.reasoning_effort` or
`stet suite discover --reasoning-effort low|medium|high|xhigh|max` pins and records
the native Codex effort under `llm_policy`. It requires Stet's direct Codex
binary resolution; Stet refuses an explicit `--ai-cmd` or `repo_wrapper`
instead of silently ignoring the requested effort.

After >= 80% gold pass, verify test_cmd relevance: pick a task with test
patch, confirm test_cmd runs those files. Under `--llm-install-config`, build
attempts runner-neutral selector evidence for generated whole-suite verifiers.
Explicit `--test` or config-provided test commands remain the task commands
unless the repo declares a `test_selector` config. Set
`test_selector.command_intent: declared_exact` only when the admitted raw
command is already the intended scoring authority; Stet executes it unchanged
and still requires a complete named-test base-fail/gold-pass differential.
Use `declared_broad` when the raw command is the immutable parent. Stet proves
that parent first, and a derived compressed child replaces it only after an
independent replay preserves the same complete named-test differential; an
unattested or mismatched child leaves the parent in authority.
During strict F2P proof,
Stet may derive flags-preserving Bazel label candidates when `bazel query` (or
Bazelisk) resolves a package pattern to actual test-rule labels and proves their
direct srcs, Rust crate srcs, direct data source files, or buildfiles cover
required test-patch directories. Large-package reverse-dependency recovery first query-proves every changed source label; a missing or ambiguous source abstains before any reverse-dependency query. Recursive patterns are never recorded as strict F2P identities. An actual label is accepted only after the same dynamic base-fail/gold-pass check as other targeted candidates. When Bazel candidate
derivation abstains (query pattern failure, unsafe/out-of-pattern label, budget overflow, or no covering target), the build skips the task unless a manual fixed-manifest build explicitly sets `test_selector.fallback: keep_broad`. Only that explicit mode may rerun the original broad command for base+gold under the same multi-run flake policy, and it accepts only a physical broad base-fail/gold-pass recorded as `proof_strength: proven_dynamic_f2p`; `abstained_kept_broad` alone is not execution proof. Stet never falls back to an incomplete label subset. Overflow recovery may use `--keep_going` only for source-rdeps after every changed source is strictly proven; a typed transient `ExternalDepsException`/exit-37 query receives exactly one same-task retry. If that retry is exhausted during selector work, the task is rejected with `runtime_classification: query_retry_exhausted` and manifest canary selection continues; timeout, cancellation, auth/toolchain failure, and other shared infrastructure failures still fail closed. Query attempt provenance records exit code, complete/partial mode, elapsed time, redacted diagnostics, and digests. `--bazel-candidate-budget` / `build.bazel_candidate_budget` bounds the same full candidate set in pre-material selection and verification (default 16, maximum 4096), while `--bazel-dynamic-attempt-budget` / `build.bazel_dynamic_attempt_budget` separately bounds dynamic attempts; neither path truncates or samples first-N labels. Infrastructure failures (disk/extraction errors, missing toolchain binaries, selector crashes) classify as `executor_runtime_error`, skip the task instead of minting a fallback proof, and are never recorded as `f2p_failed`.
If a base verifier fails before an intended changed test executes—for example,
zero-test import, collection, or generated-fixture setup failure—Stet records
`verifier_pretest_failure` and abstains instead of minting dynamic F2P.
Generated whole-suite verifiers may also narrow after
deterministic filesystem package/path/file proof for supported path runners.
Each task's existing
`build_logs/test_selection.json` path now carries `schema:
test_selection/v2`, stable reason codes, runner/target metadata, proof source
and strength, selected targets, covered paths, fallback, setup blocker class
when known, and a legacy v1 projection. Unsupported, ambiguous, malformed,
stale, or missing evidence keeps the broad command with `left_broad` or
`abstained`; selector coverage is corpus evidence, not model-quality evidence.
For authored tests, the receipt keeps two authorities distinct: `selected_commands`
and `discriminator_set` explain the narrow base-fail/gold-pass admission witness,
while `terminal_coverage_commands` retains the complete selector-approved
authored surface that candidate validation must pass. A test may therefore be
required for scoring even when it passes at base and is not a discriminator.

The proof command and the scored command are not the same command, so Stet now
checks that the scored surface can actually observe the proven oracle. For Go
runners it compares the package patterns in the task's persisted test command
against the package holding the proven discriminators; `go test` builds one
binary per directory, so a scored `./internal/a/...` can never compile an
oracle in `internal/b`. That task is unresolvable by construction, so the build
rejects it with `oracle_not_compiled_by_scored_command` naming both command
sets. The check fails open. A non-Go runner is out of scope and records
nothing. A wrapper or shell-composed command, an operand-less `go test`, or any
pattern set the gate cannot resolve is admitted with `oracle scoring coverage
undetermined` appended to the selection receipt's reason, so the gap is
auditable rather than invisible. Only a proven mismatch rejects.
Automatic discovery additionally persists a `scoring_surface` target ledger.
Every authored target has a required, excluded-with-evidence, or unresolved
disposition, and required targets must be observed in a reporter-attested gold
run of a persisted scoring command. `complete` is the default READY state;
`broad_complete` requires explicit policy, while `scoring_surface_unresolved`
rejects the task. Historical receipts without the ledger remain `legacy_absent`.
When a task carries persisted `validation.fail_to_pass_tests`, Harbor export
regenerates `tests/test_outputs.py` from that ordered list instead of the
original install-config test command, so default Harbor-projected evals and
explicit retests execute the same F2P scoring authority.
Compile/typecheck-only base failures are labeled `compile_only`, not assertion
evidence. Every terminal scoring command is runner-native and must pass on gold
before it is persisted.
`proof_strength: selector_command_unverified` (reason `f2p_proposal_differential_unattested`)
is reserved for a base-fail/gold-pass result on a non-extractor-derived
command that lacks an attested named-test differential (>=1 named test
parsed as passing at gold and failing/absent at base from `go test -json` or
TAP output) — an exit-code-only differential alone never mints
`proven_dynamic_f2p` in that case. The headless setup agent's accepted oracle
proposal path is the built-in selection mode that binds a proposal-derived
command to this prover, so an accepted proposal without an attested
differential is what surfaces this value.

When the test command has no function-level extractor (an unrecognized runner)
and no accepted proposal binding, Stet still attempts a coarse file-level
recovery: it appends each changed test file from `test.patch` (added-line
hunks, deduped and capped) as a trailing positional argument and runs the same
base-fail/gold-pass loop. A successful proof is real F2P evidence but stamps
`proof_strength: narrowing_unverified` with `broadness: broad` and
`strictness_status: narrowing_unverified` — the runner may have ignored the
file argument and executed the whole suite, so file-level blast radius is not
claimed. If that rung also finds no proof, the abstain error names the
unrecognized command and the routes forward (enable the setup agent / oracle
proposal path, or a fixed manifest with `test_selector.fallback=keep_broad`).

Repos may declare a lower-trust selector input surface in `.stet/stet.yaml`:

```yaml
test_selector:
  runner: bazel
  selector_command: .stet/select-tests --changed-files-json <path>
  fallback: keep_broad
```

Stet records digest/provenance/trust state for this config. It does not treat
arbitrary selector-command output as proof unless Stet can normalize and
cross-check it.

### `test_selection` override (workspace layouts the auto ladder can't infer)

When the zero-config candidate ladder abstains on a custom layout (monorepos,
nx/turbo, bespoke runners, non-standard roots), declare a `test_selection` block
in `.stet/stet.harness.yaml` to supply the missing layout knowledge:

```yaml
test_selection:
  command_template: "npx vitest run {file_rel_project}{name}"
  path_strip_prefix: frontend        # optional, when no project matches
  projects:
    - glob: packages/*               # most-specific match wins
      cwd: packages/zod              # optional: run from this dir
      project_flag: "--project zod"  # optional: rendered as {project_flag}
```

Placeholders: `{file}` (repo-relative test path), `{file_rel_project}` (`{file}`
with the matched project's glob-dir or `path_strip_prefix` stripped), `{name}`
(quoted name filter rendered as ` -t '^name$'`, vitest/jest style; empty for
file targets), `{project_flag}`. Package-based runners (cargo/go/maven/gradle/
dotnet) select by package not file path, so use `{project_flag}`/`cwd` and omit
`{name}` for those.

Override candidates are tried **ahead of** the auto ladder but are still
proof-gated by the same base-fail/gold-pass run: a wrong block (unsafe path,
unknown placeholder, or a changed test file that matches none of the declared
`projects` globs) **fails the build loudly** — never a silent `repo_tests_only`
or a falsely-included cell. When `projects` is set, every changed test file must
match a glob; use `command_template` alone (no `projects`) for blanket coverage
of mixed layouts. The winning rung is recorded as `config-function#N` /
`config-file#N` in `DynamicProof.Rung`.

`stet init` pre-fills a **commented** suggestion when it detects a workspace
(pnpm / npm / nx / turbo / lerna / Cargo / go.work / Maven / Gradle / .NET);
review, adapt, and uncomment it. `stet dataset regenerate-f2p` operates on a
built dataset with no source repo, so it ignores the override and re-proves via
the auto ladder only. It runs directly on exported corpora: it resolves node PM
script aliases (`pnpm`/`yarn`/`npm test` -> the `vitest`/`jest` runner in
`package.json` scripts.test), splits a multi-step `test_cmd` (last entry is the
narrowed test command, earlier entries run as preamble first), and synthesizes
`solution.sh` when a task omits it. The gold pass-to-pass suite stays the broad
original command whenever an alias is resolved or a preamble exists.
Regeneration also refreshes the authored-target `scoring_surface`; only
`complete` tasks count as scoring. Broad or unresolved surfaces remain
non-scoring with current diagnostics instead of inheriting stale READY evidence.
An identity-matched task that already carries complete dynamic F2P authority,
the requested backend, and at least the requested flake policy is rebound and
reused without Harbor replay. Progress and resumable infrastructure blockers
are written atomically to `.stet/dataset-regenerate-f2p.v1.json`; infrastructure
failure leaves the task's existing scoring artifacts unchanged.

**CHECKPOINT: Report iteration results. Proceed to scale on approval.**

To find a launchable rules slice from a built dataset without manually splicing
replacements:

```bash
stet suite select --suite-manifest .stet/rules/stet.suite.yaml \
  --target-valid 5 --oversample 4 --out .stet/rules/replay-valid \
  --change-manifest .stet/rules/stet.change.yaml --json
```

If the receipt is low-yield, treat it as historical replay attrition, not proof
that the merged change request failed tests. Follow the receipt's dominant invalidity
categories before widening the range or accepting a smaller exploratory slice.

## Docker Desktop Capacity Budget

Before scaling Docker-heavy build batches, check for stale state:

```bash
docker ps
docker system df
docker network ls
```

If no Stet/Harbor run is active and Docker has stale stopped containers,
Harbor task images, or unused per-run networks, inspect with Stet first:

```bash
stet harbor cleanup
```

Apply only the confirmed Stet-owned plan with `stet harbor cleanup --apply`.
Add `--prune-buildkit` only when broad Docker BuildKit cache cleanup is
acceptable. Do not delete `.stet` run roots or `~/.cache/stet` evidence
artifacts.

To discover where Stet is using disk, run `stet artifacts doctor` instead of
raw `du`; it reports per-root pressure plus, with `--global-caches`/`--docker`,
shared cache and Docker objects:

```bash
stet artifacts doctor --repo . --roots .stet,.tmp --global-caches --docker --json
stet artifacts scratch status --json
```

Worktree verifier/validation roots and Harbor host staging roots use a managed
global scratch registry. Normal completion and cancellation release them;
debug retention expires after 24 hours. Run `stet artifacts scratch reconcile
--json` to remove only registered expired roots. It never sweeps arbitrary
temporary paths, and it does not touch Docker/BuildKit or persistent Harbor
caches.

For an ad-hoc local tool command, use `stet artifacts scratch exec --owner
<owner> -- <command>` rather than setting cache paths under `/tmp` yourself.
It leases `TMPDIR`, Go build/temp, uv, and Bazel state, while preserving any
explicit `GOMODCACHE`.

Doctor inventories published reference-mode Git authorities as fully protected
storage with observed task reference counts. Compact cannot remove them yet;
`no_observed_reference` is diagnostic and is not deletion permission.
Doctor also emits a read-only lifecycle plan for managed roots, including the
valid `hot|compacted|archived|retired` state (or protected `unknown` for an
invalid/ambiguous receipt), local/restore-required/unavailable
capabilities, evidence consequences, and a metadata-bound preview ID. It does
not hash all artifact contents and is not mutation authority. Treat pins and
leases as separate safety constraints. An `unknown` exclusive physical reclaim
estimate is informational and never promises freed filesystem blocks.

Successful compare/run completions now auto-drop their regeneratable scratch
(`.harbor-dataset/` and `.smoke/`) while preserving evidence; set
`STET_KEEP_SCRATCH=1` to keep it for debugging. To reclaim a backlog, prefer the
native compact engine over manual `rm` so retention contracts and seals are
honored. Scope it to one root or the whole repo, and always preview first.

`STET_SCRATCH_DIR` (absolute path) moves the managed scratch base to another
volume, which is how you keep compiler caches and tarball repacks off an
internal SSD. The base moves as one unit — roots, descriptors, receipts, and the
registry lock — so nothing scratch-shaped stays behind, and Stet proves the
volume enforces file locks before using it, refusing with an infra error on
filesystems such as exFAT that grant every lock. Be honest about what it does
not move: Docker layer storage lives in the Docker VM disk image, is the
largest single consumer of a build, and no Stet variable redirects it. The
dataset output tree and the worktree verifier runtime root beside it both follow
`--out` and have no variable of their own, so point `--out` at the spill volume
to move them. The Harbor export cache is the one that is separately settable,
via `STET_HARBOR_EXPORT_CACHE_DIR` (it otherwise follows the user cache
directory).
Removable volumes are slower and can disconnect mid-run, which surfaces as an
infra failure rather than a silent fallback to the internal disk.

A finished Harbor run also reclaims the Docker containers, Compose networks, and
tagged task images it created, instead of leaving them for the next run's
preflight sweep. Reclaim is scoped by trial identity, so a concurrently running
trial's objects, `stet-source-pack:*` base images, and the BuildKit build cache
are never touched, and a failure only warns. It removes tagged per-trial images
only: dangling or untagged layers are left to the preflight sweep. Reclaim is
also skipped wherever the Docker preflight sweep is skipped, including
non-Docker Harbor environments such as Daytona. Set `STET_KEEP_RUN_DOCKER=1` to
keep a run's containers and images for debugging.

The Harbor uv cache for the pins currently in use carries a 10 GiB ceiling,
checked when Stet resolves the pin directory, and at most once every five
minutes — so an immediate re-run after lowering the ceiling will not re-enforce
straight away. Over budget, it removes least-recently-used buckets from a fixed
allowlist of remotely-fetched wheel and registry-index caches (`simple-*` and
`wheels-*` only), skipping any bucket touched in the last hour. Read this scope
literally: the ceiling does **not** bound `archive-*`, which holds the unpacked
package trees that `environments-*` symlinks into and is the bulk of a warm
cache. Those, the managed `python`/`tools` roots, `sdists-*` and `builds-*`
(local-source and PEP 517 build state), and any bucket a future uv version
introduces are never removed, because the pinned Harbor invocation keeps live
state there. Note also that reusing a cached
entry does not update its mtime, so the one-hour skip is a write-recency signal,
not proof of idleness — it is safe only because every bucket in the allowlist
costs at most a re-download. If nothing is evictable the ceiling warns and
proceeds rather than failing a run, so a cache dominated by `archive-*` can sit
above the limit. Set `STET_HARBOR_UV_CACHE_MAX_BYTES` to change it, or `0` to
disable; it takes a byte count with an optional KiB/MiB/GiB/TiB or KB/MB/GB/TB
suffix, all interpreted as binary multiples, and an unparsable value warns and
falls back to the default.

A second ceiling, `STET_HARBOR_UV_ARCHIVE_MAX_BYTES` (default 10 GiB, same
suffix rules), covers exactly what the first one cannot: `archive-v*` plus
`environments-v*`. It never deletes anything — a live `uv tool run` keeps its
interpreter inside those directories — so exceeding it prints one warning naming
the measured size and the ceiling, and the run proceeds. If the family can only
be measured partially, the reported total is a lower bound and an under-budget
answer warns as uncertain. That family is reclaimed only when the pin itself
retires, so treat the warning as a signal to investigate an abnormally large pin
or to raise the value; `0` disables it, and disabling both knobs makes the pass
fully inert. If you already set `STET_HARBOR_UV_CACHE_MAX_BYTES=0` to switch the
pass off, set `STET_HARBOR_UV_ARCHIVE_MAX_BYTES=0` as well — otherwise this
second ceiling still runs and writes its stamp and lock into the pin.

For a configured filesystem archive backend, `stet artifacts archive --repo .
--root <completed-root> --backend <id> --json` previews moving only raw replay
trajectories while keeping canonical reports, decisions, provenance, compact
patches, validation evidence, source packs, and Git authorities local. Apply
only with the returned current `--plan-id` plus `--apply`; restore uses the same
preview/review/apply flow. Physical reclaim remains `unknown`, so do not present
same-filesystem archival as disk-budget relief.

To prevent buildup, opt in with `stet artifacts policy --repo . --max-bytes N
--high-watermark-bytes N --low-watermark-bytes N` plus age and batch limits.
Admission and successful completion run one bounded pass. Stet compacts first
and archives only through a configured, validated backend; it never retires
automatically. `stet artifacts reconcile --repo . --json` reports logical
local reduction separately from unknown physical reclaim. New admission is
refused if the bounded pass still exceeds the hard budget.

Before considering retirement, refresh the stable-ID dependency graph with
`stet artifacts reachability --repo . --json`. Use expiring `stet artifacts
lease` records for active consumers; leases and pins are independent. `stet
artifacts retire --repo . --root <root> --json` persists a content-bound review
plan. Apply only with its exact `--approve PLAN_ID`; the command immediately
rechecks mutable safety inputs and exact deletion targets. Minimal local
reports, decisions, provenance, compact patches, and shared stores remain.
Receipt-only retirement is off by default and requires policy opt-in plus
explicit `--receipt-only --approve-receipt-only`; replay, repair, and regrade
then become unavailable and require a rerun.

```bash
# One root: status, preview, then reclaim (default --level all = compact bounded
# patches AND evict scratch; --level scratch|patch narrows).
stet artifacts status --root <root>
stet artifacts compact --root <root> --dry-run
stet artifacts compact --root <root>

# Repo-wide: dry-run by default; apply explicitly with an age guard.
stet artifacts compact --repo . --dry-run --json
stet artifacts compact --repo . --apply --older-than 14d

# Also include stale Docker/Harbor daemon resources in the same JSON envelope.
stet artifacts compact --root <root> --include-docker --dry-run
```

Add `--include-datasets` only when you also want to remove verified built
dataset directories, `--include-caches` to prune superseded out-of-repo
Harbor export caches, and `--include-docker` to also report/apply stale
Docker/Harbor daemon resources in the same JSON envelope (same safety gate as
`stet harbor cleanup`: refuses to remove anything if any Stet-owned Docker
resource is active anywhere; never prunes BuildKit cache without
`stet harbor cleanup --prune-buildkit`). Compact preserves
`patch_retention.v1.json` contracts and writes a `cleanup.v1.json` seal, but
never removes trajectories, APFS snapshots, or whole run roots.
`stet harbor cleanup` remains the dedicated Docker/Harbor surface; reclaim
refuses an active or partial root unless `--force`, and is always a no-op on a
pinned root (`stet artifacts pin`).

When Docker Desktop cannot allocate more memory, tune concurrency instead of
raising resource limits. Start with `--workers 2` for dataset builds. For eval
runs, budget effective concurrency explicitly:

- harness phase: `model-workers * harbor-concurrency`
- validation phase: `workers * command-workers`

Keep validation pressure around 5 or lower when Docker networking is strained.
For Claude Code compare/rules runs, prefer `--harbor-concurrency 2`; for Codex
runs, raise one axis at a time and watch `docker stats` / `docker events`.

## Phase 3: Scale + Audit

Discover in large batches using non-overlapping rev-ranges. Discover is cheap
(no Docker) — launch parallel discover batches on different ranges.

```bash
# Parallel discover
stet suite discover --rev-range main~200..main --limit 200 --output manifest-batch1.yaml
stet suite discover --rev-range main~400..main~200 --limit 200 --output manifest-batch2.yaml

# Sequential build (Docker is the bottleneck)
stet suite build --manifest manifest-batch1.yaml --out $OUT --workers 2 ...
stet suite build --manifest manifest-batch2.yaml --out $OUT --workers 2 ...
```

Course correction:

| Signal | Action |
|---|---|
| Repeated package-download flake | Harden the Harbor Dockerfile with retries / mirrors |
| Gold pass < 50% | Toolchain drift — fix config or stop |
| Discover pass < 15% | Diminishing returns |
| Docker errors | Kill zombies, reduce workers |

Stop expanding if 3 consecutive batches yield < 5 new tasks.

Every rejected candidate leaves `rejected/<taskID>/rejection.json` (task ID,
skip reason, error, timestamp, attempt) plus its preserved verifier logs, so a
rejection is always auditable after the fact. To re-verify eligible rejections
in place without redoing accepted work, rerun with `--retry-rejected`
(manifest mode only, mutually exclusive with `--restart`): it reuses accepted
task dirs byte-for-byte, retries only `f2p_failed` / `gold_validation_failed` /
`executor_runtime_error` classes, appends each retry under `attempts/<n>/`
without deleting prior receipts, and refuses a retry if the on-disk patch no
longer matches the manifest's recorded checksum. A root left by a run
interrupted before `build-summary.json` was written is recovered from its prior
task and `rejected/` evidence instead of failing, while an empty or mistyped
`--out` still fails rather than silently starting a fresh build. Build
verification reruns
default to 2 attempts (`--flake-reruns N` to override); a divergent outcome
across attempts is rejected, never silently accepted.

When retained rejection sidecars exist, `build-summary.json` also carries a
bounded `skip_evidence` projection with the reason count, typed stage/signal/
retryability/runtime classification, a redacted error, and relative artifact
references. The onboarding receipt mirrors this under
`candidate_pool.skip_reasons[].evidence`; use the task-level `rejection.json`
for complete per-task authority.

For `--source-mode reference`, retry is still manifest-only: it reopens the
recorded immutable git authority and refuses altered patches, task identity, or
authority evidence before touching rejected evidence. It never recreates a
portable snapshot or rediscovers a rev-range.

Inline audit at target count:
1. Empty test patches -> flag for removal
2. Lockfile/CI-only artifacts -> flag
3. Patch size: reject < 80 lines or > 1500 lines
4. Non-test file ratio: flag > 80% test files
5. Spot-check ai_task quality

Update `apex/tasks/agent_docs/datasets.md` with the finalized recipe.

## Prompt shape (`--prompt-shape`)

`stet suite build` defaults to `--prompt-shape self-contained-natural`, which
emits the `ai_task` verbatim. Enrichment writes `ai_task` as a single
imperative sentence (under 40 words) naming the behavioral outcome, not the
mechanism, so the agent still discovers the files and chooses the
approach. The manifest path
(`stet suite discover`) carries `ai_task` from discover-time enrichment, which
also writes an `ai_task_provenance` receipt build checks (see below). For
`--rev-range` and `--base/--head` paths, build generates `ai_task` after patch
split by calling the configured `--ai-cmd` against the split gold patch plus
PR/MR or commit context; the resulting provenance records `selected_source:
ai_task_generated` (vs `ai_task` for manifest-carried). Without `--ai-cmd`
under the default shape, rev-range tasks are skipped with reason
`ai_task_generation_unavailable` and base/head builds fail with the same
reason (single-task; no partial dataset is produced). If the AI call or the
parse of its output fails, the reason is `ai_task_generation_failed`.
Explicit `--prompt-shape self-contained-natural` keeps the existing hard
failure (`prompt_shape_requires_ai_task`) when `ai_task` cannot be produced.
Every task records the decision under `meta.prompt_provenance` in `task.yaml`,
and `build-summary.json` reports `prompt_shape_fallbacks`,
`prompt_shape_explicit_failures`, plus the two `ai_task_generation_*`
counters.

### Legacy prompts are a recorded degradation

`--prompt-shape legacy` (and the `ai_task_missing` fallback to it) produces
instructions made of commit subjects or PR prose, not a synthesized user-style
prompt. Both routes now require `--allow-legacy-prompt-shape`; without it
build refuses (`legacy_prompt_shape_not_allowed`) and the affected task is
rejected instead of materialized. With the opt-out the corpus is marked
degraded: `build-summary.json` records `prompt_regime: legacy-degraded`,
`prompt_regime_certifiable: false`, `legacy_prompt_tasks`, and
`certified_ready` (ready minus legacy tasks). Legacy tasks are not certified
READY.

### Manifest `ai_task` must carry a generation receipt

`ai_task` is the only manifest field build cannot recompute from the
repository, so its presence is not evidence that a model wrote it: a
hand-edited manifest fills the field exactly as `stet suite discover` does.
Every field of the receipt blocks themselves — `ai_task_provenance` (generator,
model, prompt and response digests, plus a digest of the `ai_task` value) and
the older `llm_diagnostics.enrichment` reference — is equally hand-computable,
so build does not accept either block on its face. It verifies them against
the enrichment response `stet suite discover` retains next to the manifest at
`llm-diagnostics/<task_id>/enrichment.raw.txt`: the file must resolve under the
manifest directory, digest to the recorded `response_sha256` (both copies of it,
when `ai_task_provenance` is also present), parse, and carry an `<ai-task>` body
equal to the manifest's `ai_task`. Re-deriving the instruction from the retained
response is the check; the digests only tie the receipt blocks to that response.

A manifest separated from its `llm-diagnostics/` tree can therefore no longer be
certified, whatever receipts it carries. Keep that directory alongside the
manifest when moving or copying it, or rebuild with `stet suite discover`. A
`raw_response` that is absolute or escapes the manifest directory is refused
without being read.

This stays provenance hygiene, not a trust boundary against the tool that wrote
the manifest: it establishes that the instruction came out of a recorded
enrichment call rather than a curation hypothesis typed into the field, and a
producer that fabricates the response file too can still satisfy it.

When the instruction cannot be re-derived — no retained response, digest
mismatch, unparseable response, or a different `<ai-task>` — the task is skipped
with reason `unattested_ai_task_not_allowed`; rebuild the manifest with `stet
suite discover`, or pass `--allow-unattested-ai-task` to admit it as a
recorded degradation (`prompt_regime: unattested-provenance`,
`prompt_regime_certifiable: false`, `unattested_prompt_tasks`). Such tasks are
not certified READY.

Certification is a positive claim, not the absence of a known failure:
`prompt_regime_certifiable` is true only when `attested_prompt_tasks` accounts
for every ready task, and `certified_ready` is that attested count. A corpus
built before this check reads as not certifiable when its summary is
re-normalized, because nothing in it establishes where its instructions came
from.

`prompt_regime` is a dataset-version property. A `legacy-degraded` or
`unattested-provenance` corpus is not baseline-comparable with a
`synthesized-natural` one; do not compare a frozen baseline across that
boundary.

### Gold-identifier leak gate

Synthesized instructions pass a deterministic (no-model) gate before a task is
materialized. Build extracts code-shaped identifiers (snake_case, camelCase,
PascalCase) that gold.patch added lines introduce and that do not appear in
the exact base tree or pre-implementation human text (PR title/body, commit
messages). If the instruction names a survivor, the task is rejected with
reason `prompt_gold_identifier_leak` and the offending identifiers are named.
Rerun build to synthesize a fresh instruction.

Build separately requires a gold-added copy literal to appear verbatim in the
synthesized instruction when the selected hidden test patch also binds that
exact literal. This test-bound intersection avoids guessing whether
language-specific source strings are user-facing while still rejecting an
instruction that omits exact copy its hidden assertions require. A missing
bound value rejects the task with `prompt_missing_underivable_literal`.

### Required-interface disclosure (Go)

Greenfield-API tasks whose hidden tests compile against exact gold identifiers
absent from base get a compact "Required interface" block appended to the
synthesized prompt naming the exported surface those tests bind (function /
type / field names). Disclosure is derived from fair (non-private-binding)
tests present in `test.patch` at prompt assembly — it is not yet re-narrowed
to the finally proven F2P selector set. Provenance records the disclosed set
under `prompt_provenance.required_interface`. The leak gate carves these
identifiers out so disclosure and leak-rejection cannot conflict.

Tests that reference gold-introduced **unexported** symbols are deselected
per-test with reason `binds_private_surface` in `build_logs/test_selection.json`
(`deselected_targets`). When nothing fair survives, proof strength is demoted
(`private_surface_demoted`) rather than hard-rejected.

`deselected_targets` also records candidates the F2P ladder deliberately did
not spend a trial on. Both apply only to build-system-query-derived candidates
(Bazel today); explicit test commands and proposal- or extractor-derived
candidates always run and always fail closed. `redundant_variant_coverage`
means a config-variant pseudo-label (`.asan`, `.dbg`, `.tsan`, …) was skipped
because an already-proven label covers every path it covers.
`no_test_targets` means the candidate matched no test target at all (Bazel
exit 4), so nothing ran and nothing failed; it is a benign skip, not a failed
trial, and is never retried. If every candidate is skipped, the task still
ends with no F2P proof.

For materialized tasks with selector evidence, `build-summary.json`
also includes a separate `test_selector` rollup with selector status,
reason-code, proof-strength, runner, target-kind, fallback, and legacy-v1
counts.

## Common Next Steps

Each phase checkpoint recommends one concrete next step:

- `approve`: proceed to next phase after reviewing checkpoint results
- `rerun`: retry the current phase after a config or toolchain fix
- `stop`: halt the pipeline at the current phase

## Harbor Dockerfile Starting Points

`stet init` generated Dockerfiles now install a real Go/Node+pnpm/Rust/Bazel
toolchain automatically, so you don't hand-add one for those languages; uv
repos still get an unpinned uv bootstrap. Use these as reference or as manual
starting points for a custom Dockerfile. Keep the actual repo test command in
`stet init --test`.

### Python (uv)
```dockerfile
FROM ghcr.io/laude-institute/t-bench/ubuntu-24-04:20250624
RUN apt-get update -qq && apt-get install -y -qq git make curl && rm -rf /var/lib/apt/lists/*
# install Python/uv version that matches CI here
WORKDIR /app
ADD repo.tar.gz /app
RUN uv sync --frozen --all-packages
```

### Node / pnpm
```dockerfile
FROM ghcr.io/laude-institute/t-bench/ubuntu-24-04:20250624
RUN apt-get update -qq && apt-get install -y -qq git curl && rm -rf /var/lib/apt/lists/*
# install Node + pnpm versions that match CI here
WORKDIR /app
ADD repo.tar.gz /app
RUN pnpm install --frozen-lockfile
```

### Go
```dockerfile
FROM ghcr.io/laude-institute/t-bench/ubuntu-24-04:20250624
RUN apt-get update -qq && apt-get install -y -qq git curl build-essential && rm -rf /var/lib/apt/lists/*
# install Go version that matches CI here
WORKDIR /app
ADD repo.tar.gz /app
RUN go mod download
```

### TypeScript (pnpm)
```dockerfile
FROM ghcr.io/laude-institute/t-bench/ubuntu-24-04:20250624
RUN apt-get update -qq && apt-get install -y -qq git curl && rm -rf /var/lib/apt/lists/*
# install Node + package-manager versions that match CI here
WORKDIR /app
ADD repo.tar.gz /app
RUN pnpm install --frozen-lockfile --prefer-offline
```

### TypeScript (npm)
```dockerfile
FROM ghcr.io/laude-institute/t-bench/ubuntu-24-04:20250624
RUN apt-get update -qq && apt-get install -y -qq git curl && rm -rf /var/lib/apt/lists/*
# install Node version that matches CI here
WORKDIR /app
ADD repo.tar.gz /app
RUN npm ci
```
