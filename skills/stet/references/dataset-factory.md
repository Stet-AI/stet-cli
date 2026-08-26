# Dataset Factory admission

Use the Factory before any model run when the request needs a source-bound
task corpus. It does not infer a corpus from archive contents or historical
outcomes.

Run the no-spend source boundary with a sealed request and immutable archive:

```text
stet suite factory universe \
  --request <sealed-request.json> \
  --authority-root <root> \
  --source-id <id> \
  --source-path <relative-source.tar> \
  --source-digest <sha256:...> \
  --json
```

The source archive needs one `candidate_source_manifest/v1` that declares
`candidate_blind=true`, lists ordered exhaustive include/exclude decisions,
and binds each included candidate's base/head and solution/test patch digests
to files inside that archive. The source reference binds the enclosing archive
digest.

`needs_action` with `candidate_source_manifest` means the archive cannot supply
a lawful candidate universe. `manifest_valid_unadmitted` with
`prospective_universe_ledger` means the manifest is valid but still is not a
corpus, selection, qualification result, calibration result, or evaluation
authorization. Follow the typed next action; do not widen, substitute sources,
or treat unavailable authority as zero. Seal that ledger only with the exact
admission receipt and source references:

```text
stet suite factory universe seal \
  --request <sealed-request.json> --authority-root <root> \
  --source-id <id> --source-path <relative-source.tar> \
  --source-digest <sha256:...> \
  --admission-id <id> --admission-path <relative-admission.json> \
  --admission-digest <sha256:...> --json
```

This writes membership only. A shortfall remains a typed unavailable action;
it never becomes a selection or corpus claim.

Before qualification, use `stet suite factory universe readiness` with the
same sealed request, source, admission, and ledger references. It never turns
patches or commit text into task instructions, setup, test evidence, or a
corpus. If an archive lacks a complete candidate-bound task-materialization
manifest, it returns `candidate_task_materialization_manifest` as one typed
new-request action: adding an embedded source-bound manifest changes the
source digest and cannot repair the old request in place.

`stet suite factory universe materialization-plan` records the source-only
facts available for every included candidate (base/head, patch identities,
optional commit name, and declared command candidates). They remain unverified
and do not become instructions, setup, qualification, calibration, selection,
or a corpus. It returns a typed new-request action for the embedded
task-materialization manifest.

When readiness is `manifest_present_unadmitted`, the source may authorize the
narrow strict-F2P producer below. It requires a source-embedded
`candidate_qualification_runtime_manifest/v1` and
`candidate_qualification_policy/v1`, plus the exact readiness receipt. The
runtime manifest binds an allowlisted source argv, root cwd, worktree bytes,
and tool identity. It supports `make check` or the sealed GraphQL Go argv—no
shell, inferred command, or fallback. A Go source also needs a sealed
workspace and frozen dependency cache; qualification runs offline with its own
module/build caches. The output is per-task raw F2P and functional
qualification evidence only. It does not calibrate, select, call a model, run
comparison arms, or authorize a corpus.

```text
stet suite factory universe qualification \
  --request <sealed-request.json> --authority-root <root> \
  --source-id <id> --source-path <relative-source.tar> --source-digest <sha256:...> \
  --admission-id <id> --admission-path <relative-admission.json> --admission-digest <sha256:...> \
  --ledger-id <id> --ledger-path <relative-ledger.json> --ledger-digest <sha256:...> \
  --readiness-id <id> --readiness-path <relative-readiness.json> --readiness-digest <sha256:...> \
  --json
```

If its source execution contract is missing or the local toolchain is not
available, it returns one typed action. Do not treat that action, a successful
F2P receipt, or a deferred instrument calibration as selector or corpus
authority.

For the maintained Stet medium corpus, select only with the named
`stet.medium-corpus.v2` program. It verifies the complete 60-task qualification,
admits only canonically bound base-fail/gold-pass rows, and requires 25-60
eligible tasks before selecting exactly 25, split into 15 refinement and 10
protected holdout tasks. It also requires the sealed product families to remain
represented in both splits. The CLI rejects caller-chosen cardinalities; the
legacy medium v1 and Stet golden v1 programs keep their existing compositions.

Project a completed maintained-medium split with `stet suite factory universe
handoff`. The receipt binds all raw F2P references, selected source/runtime
members, exact reserve order, and strict qualification rejections. It exposes
only source-derived representation/size/runtime evidence and returns one typed
Managed action while ordinary-consumer reach and candidate/grader
differentiation remain unmeasured. Do not present this intermediate receipt as
a ready corpus or use it to authorize providers, graders, or holdout execution.

Use `stet suite factory universe handoff quality` for the supported no-provider
consumer check. It runs base and gold only for the 15 refinement tasks with
the sealed typed argv and offline cache. A base compile failure counts only
when every diagnostic is a missing additive API on an applied authored test;
gold must reach and pass. Failed selected rows consume verified reserves in
the frozen order through a source-bound membership successor, never by model
outcome or holdout inspection. A failed reserve is skipped only after its
sealed typed failure receipt is verified; resume does not execute that reserve
again. A consumer-valid reserve that would break the sealed refinement family
band is rejected by a typed Factory receipt and skipped in the same frozen
order. The command then emits a Factory quality result.
That result may establish consumer reach and names only consumer-proven reserve
substitutions. It partitions remaining reserves into consumer-ready,
consumer-invalid, and qualification-only evidence, with exact proof/failure
references. Differentiation and headroom stay unmeasured until Managed
candidate evidence and Agentic Grading diagnostics arrive. It never executes
protected holdout.

When an operator explicitly supplies the immutable pre-partition quality
receipt together with its exact terminal membership, the command follows only
the matching partition-complete `reserve-status` successor. It validates the
successor normally and does not rewrite either receipt.

Use `stet suite factory universe handoff quality readiness` after that result
is sealed. It emits the Factory measurement-readiness receipt and immediately
performs a strict Managed read. The receipt reports effective refinement family
balance, typed package/test coverage, structural and observed-runtime ranges,
verifier-mode mix, and exact duplicate surfaces. These are structural and
operational proxies only: candidate saturation, model headroom, grader
variance, and semantic redundancy remain unmeasured, and holdout is untouched.

Use `stet suite factory universe handoff quality readiness decision` with the
exact readiness digest before handing the refinement panel to grading. It
seals one provider-free packet read identically by Managed and primary Agentic
Grading. The packet distinguishes structural headroom from empirical
differentiation, flags indirect or partial verifier coverage, and requires
holistic maintainability, abstraction, and codebase-fit grading; it never
opens protected-holdout task contents or runs candidates or graders.

Refresh an accepted packet with `stet suite factory universe handoff quality
readiness decision refresh`, passing the accepted decision digest and current
measurement-readiness digest. The command returns an immutable `no_change`
receipt with the same effective decision identity, or an immutable successor
when compatible source/consumer structural evidence changes. It rejects
request, source, selection, membership, or 15/10 split drift and never infers
empirical saturation or semantic redundancy from structural proxies. No task,
candidate, provider, model, grader, or holdout execution occurs.

Use `stet suite factory universe handoff quality readiness admission` to turn
that exact decision into a read-only ordinary Managed handoff. Supply the
sealed readiness and decision digests, an executable candidate binary, the
producer commit, a whole-operation start time, and an empty output root. The
packet contains only the 15 refinement tasks, preserves zero holdout access,
maps the logical harness to `claude-code`, and binds resume/deadline,
worktree-artifact, grader, budget, usage/cost, and Trial Result contracts.
Its current worktree topology fits a 40-minute critical path inside one
absolute hour, leaving 20 minutes of positive latency reserve across resume.
Provider dispatch remains closed until separate grading, paid-timing, and
model-specific spend authority exists.

Once those typed authorities are present, release the same packet with
`... admission release`, including the preserved measured timing root. Execute
only the resulting ready packet with `... admission execute`. The execute leaf
derives both arms and concurrency from the packet, creates the no-spend
readiness receipt when needed, and resumes an identity-compatible output root
without replaying valid cells. Its terminal authority is the canonical Trial
Result written by the existing qualified closeout, not the admission packet.

After qualification, calibration, deterministic selection, leakage,
freshness, runtime, and Managed executor authorities are sealed, finish the
same chain with `stet suite factory universe finalize`. Pass every authority
as an authority-root-relative path plus the selector implementation commit.
The command verifies the request/source/policy/qualification/selection/runtime
cross-bindings and deterministically writes the ready `DatasetFactoryResultV1`,
`CorpusAuthorityBundleV1`, source/corpus receipts, and one-child
`CorpusAggregateAuthorityV1`. It performs no qualification replay, model,
provider, grader, comparison, or holdout execution. Persisted output is
idempotent and fails closed if any supplied authority or prior output drifts.
