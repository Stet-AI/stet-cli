# Test a coding-agent pull request

Use a Stet build whose `stet help run` lists `--base`. Once, commit a
one-setup Ask such as `trial.json` on the base branch. Use your real model
and effort from `stet models`. The base controls the task count, scope and attempts per setup.
Local cost estimates can be exceeded.

```json
{"tasks":8,"repeats":1,"setups":[{"model":"gpt-6.2-sol","effort":"high"}]}
```

For an extra paid observation of variation, set `"same_control": true`
with `"repeats": 1` on the base. Check that the preview shows two base
attempts and one proposed attempt per task. Only the matched pair counts
toward the ranking. For multiple matched attempts, omit `same_control`.

With `same_control`, an eligible `change_from` trial can request a direct
blind review of the change against the retry. This can affect the cost
estimate. In local `--inspect`, check `direct_change_vs_retry_review_requested`.
`true` means the plan requests that review. `false` means it does not.
Older builds may omit the field, leaving the request unknown.
After the run, check **Change vs retry** in the receipt for each task.
If it says “no direct review recorded”, report the retry separately
without inferring a preference from the two comparisons against Today.

For each change, use a full clone with an origin remote. Update the branch
to include the base. Run at the repository root with a persistent private
Root per repository outside the checkout. Review the free preview before
authorizing cost.

```sh
BASE=$(git rev-parse origin/main)
HEAD_SHA=$(git rev-parse HEAD)
ROOT="$HOME/.local/share/stet/my-repo"
stet run --root "$ROOT" --ask trial.json --base "$BASE" --head "$HEAD_SHA" --inspect
stet run --root "$ROOT" --ask trial.json --base "$BASE" --head "$HEAD_SHA" > receipt.md
```

Stet reads the two commits, ignoring local edits. Each side supplies its
one setup in `trial.json`. Change the model, harness, effort or `command`
there. A command like `["tools/prepare","fast"]` needs a tracked executable.
Keep secrets out of setup files and arguments. Stet overlays changed
instructions, skills and hook configs on the same historical tasks. It
also supplies each setup's command executable and hook configs for activation.
Other product edits stay out. Read every omitted path on stderr. Add
`--setup-path tools/check.sh` for a custom script or imported file, repeating
the flag for other paths or directories. Include both names of a rename.
Check that the harness loads the files.

Stet searches history at the base for up to the requested number of tasks.
A commit that cannot make a fair task does not use a place. Free inspection
shows stored tasks and work still owed. Choosing new tasks requires a run.

Keep the same Root across PRs. An accepted environment and eligible tasks
can carry across base commits. For the same task and setup, Stet can count
saved attempts on both sides. Changed instructions, overlays or model settings can
require new answers. Check `selected_tasks`, `answer_reuse` and `work`.

To use only saved work, add `"sample":{"retained_only":true}` to the
committed base Ask. This selects **all** eligible saved tasks even with
a `tasks` count. To narrow it, list saved source commits in the same
sample. Replace these HTTPX examples with commits from your repository.

```json
{"sample":{"retained_only":true,"commits":["a761e17abc9649d62dd1ff4c9df975c5ed1c6f99","85c5898d8e48011ab7b660fe8aac58910e45c84b"]}}
```

Check `selected_tasks` and `work.new_answers` before paying. Saved tasks
can still require new answers and reviews.

## Try your own commit on a saved report

In the report's Root, use the same `--base` and `--head` command above.
Commit a base `trial.json` like this one, replacing the report ID and
matching the model, harness, effort, other setup options and repeats of
a control on that report. Omit task counts. If the original trial used
`"sample":{"retained_only":true}`, include it on the base to repeat that
trial on the report's pinned tasks. Otherwise omit `sample`. A separate
commit list or cohort cannot narrow the report.

```json
{"board_report":"sha256:<report digest>","repeats":1,"setups":[{"model":"gpt-6.2-sol","harness":"codex","effort":"high"}]}
```

Branch from that base and commit your guide edit. The checkout origin must
match the report, and the base must contain its commit. Stet keeps the
report's source pin. It can reuse a control without an overlay when the
report supplied the exact starting files on every task. A differing base
file or an unverified historical version stops the comparison. Unchanged
hook configs stay as on the board unless named with `--setup-path`.
If the control already had an overlay, select the same files at the base
to reproduce it exactly.

For a report with a separate baseline retry, include `"same_control":true`
and `"repeats":1` on the base. If the saved change appended text to a
missing guide, committing the same bytes as a new regular file can reuse
that answer when Stet verifies the file was absent on every task. Check
`stages` for remaining work even when all answers are reusable.

List any source commits that prompted your edit in both `read_from` and
`held_out_from` on the base. For a grouped source, name the individual
commit you read. Check that `read_tasks` and `selected_tasks` together
match the saved task IDs, that the control ID matches, and that
`answer_reuse` and `work.new_answers` show the work you expect. A free
preview cannot show whether the edit helped.

To run the local comparison with saved evidence and no model calls,
replace `--inspect` with `--no-model-calls`. This writes to the Root.
Read the `frontier` line and report. `NeedsModelCall` names unfinished
work and exits with code 5. `NoModelCallNeeded` means the comparison
completed from stored work. Both can return a hold decision.

For fresh work after a report, omit `board_report` and the pinned sample and add
`--next-from REPORT` to both commands
in that report's Root. Only first-parent commits after the earlier pin and
through the base qualify. The preview lists those left after scope and
exclusions in `source_supply.eligible_commits`. Fewer tasks may qualify.
Wait for more merged work if none do.

## Prune instructions after a model upgrade

For one rule, skip the branch setup above. Use `stet help ask` to build a
private Ask. Pin the repo and commit. Give both setups the same new model,
harness, effort and attempts. Under each setup’s `overlay.files`, supply the
full file as `{"path":"AGENTS.md","content":"…"}`, first unchanged and then
with only that rule removed. For a skill use its actual path. To remove the
entire file use `overlay.removals` on the second setup. Keep the checkout
untouched. For [local coding agents](comparisons.md#from-a-question-to-a-first-comparison),
keep the same Ask and change only the placement. Save the prediction in `change_from.reason`. If the answer depends
on a specific behavior, put an observable question in top-level `question`
and check that the quote includes it.

For a local checkout, set `repo.url` to its absolute path and `repo.commit`
to the full commit. In Python, `stet.overlay_file("AGENTS.md")` reads the file
from the working directory. Verify it matches the pin, then use that entry
and the edited copy in the two overlays. Preview locally with
`stet run --ask ask.json --root DIR --inspect`.

For a pinned GitHub URL, `stet.plan_trial(control_files=[...], files=[...], ...)`
requests a Hosted preview. Use it only when authorized to send the file contents.

For a proposed Git change, use the branch workflow above. The base branch owns the optional question. Check the provider's current
prompting guidance. Choose one broad rule the model might already follow.
Keep project requirements and required output formats. For a skill, check
that the harness offers it and that the relevant sessions open it.

Commit the deletion and its prediction together. In the proposed branch's
`trial.json`, add a top-level field like this one.

```json
{"change_from":{"reason":"Removing the generic style checklist should cut reading time while preserving formatting and review quality."}}
```

Keep the setup, reasoning effort and test budget fixed. Check the reason
printed during the preview. The base still controls the tasks and repeats.
Use the same saved work for both sides. Identify the failures that motivated
the edit before reading the new answers. Report those separately from the
remaining tasks. Flag any examples already inspected. Use `--next-from`
for a later confirmation on new work.

Lead with keep, remove, or test again. Give four short findings.

1. **Uptake.** How often was the rule delivered, read, and followed? Give
   separate counts. Mark missing evidence as unknown.
2. **Behavior.** Pair one session action with its effect on the code. Cite
   the task and the strongest counterexample, including tied tests.
3. **Prediction.** Did the stated behavior change as expected? A broader
   rewrite or another model cannot settle a one-rule deletion.
4. **Tradeoff.** Compare time, tokens and cost for matched attempts. Show lost
   successes, independent review disagreements and missing attempts.

Return `setup.patch` and the apply and reverse commands from `setup-change.md`
as described in the skill. If the evidence is thin, keep the default and name
the next case that would resolve the question.

### Test whether the agent can discover a command

By default Stet offers available build and test recipes. To test a guide
without those hints, set `"withhold_recipes":true` inside **both** setup
objects. With `--base`, put it in the base branch's `trial.json` before
branching and keep it in the proposal. For example, use this on both sides
and remove just one command from the proposed guide.

```json
{"tasks":8,"repeats":1,"setups":[{"model":"gpt-6.2-sol","effort":"high","withhold_recipes":true}]}
```

Check that `--inspect` shows `withhold_recipes: true` twice and only the
intended file change. Older builds can ignore the field. Switching it on
requires answers separate from the default run. Switching it on for only
one side would mix the effect of recipe help with the guide edit.

Stet skips the recipe scripts and directions for the solver. The public
setup wrapper may still reveal or run build steps. Installed tools, the
request, repository files and hooks can also suggest commands. Independent
checks and grading still run. Check each answer's `supplied_recipes` for
both `build` and `test` false. An absent record leaves exposure unknown.
Read the sessions for the command chosen, its exit and what the agent told
the developer about skipped checks.

## Recheck a behavior the suite missed

If a trusted saved check already captures the failure, test the repair alone.
Use a reader check ID with its #N selector or a named counterexample's full ID.
Supply the complete diff against that task's base.

```sh
stet tasks replay --root "$ROOT" --check "$CHECK" --patch fix.diff --out "$PWD/repair"
```

Read the patch observations and named outcomes even on exit zero. A measured
failure still exits zero. To check the same diff against the saved task, choose
one original cell and a fresh output directory.

```sh
stet tasks replay --root "$ROOT" --cell "$CELL" --patch fix.diff --out "$PWD/preservation"
```

Compare stored `before` with `after` for hidden tests, submitted repository tests
and restored original tests. Read `after.repo_result` for protected regressions
and unresolved names. Inspect `prior_pass_changes` too. It includes earlier
passes outside the protected set, with null for missing names in paired runs.
Check for missing runs and read failure repeats before drawing a conclusion.
The runner may confirm failures on the base or reference. See `stet help replay`.

Keep a trusted regression test outside the agent's workspace. While qualification
is pending or after a task is left out, list the original submissions and retries
by exact task revision. Use the task ID with the answers you want. This selects
across all asks in the Root and excludes retests, adopted copies and controls.

```sh
stet tasks replay --root "$ROOT" --inspect
stet tasks replay --root "$ROOT" --cross-test "answers=$TASK+public:$PWD/regression.diff" --out "$PWD/regression"
```

Supply a test-only Git diff. Check exact case names on each submission and
read the base and reference separately. Even an expected failure on the base
can give exit 6. These checks do not qualify a task or change grades.

If a later revision has `review_available` true, challenge the patches with
that refused review's retained command and tests. Keep the receipt local.
Follow `revises` to the revision with the original answers, checking the request
and base commit. Use its ID as `TASK` and the review revision as `REVIEW`.

```sh
stet tasks replay --root "$ROOT" --cross-test "answers@$TASK=$REVIEW+review" --out "$PWD/review"
```

Include independent controls from inspection with one additional
`--cross-test "witness:$CONTROL_TASK@$SOURCE=$REVIEW+review"` per selected
source. Check patch IDs for repeats. See `stet help replay`. If no revision
has a usable review, record that gap. Keep diagnostic results outside grades.

For a reported comparison using its saved verifier command, use a JSON
map of test paths to base64 contents. Include the files the task's saved
command selects. Replay every reported answer for that task, including
any repeats, in a new output directory.

```sh
stet tasks replay --root "$ROOT" --cross-test "report:$REPORT=$TASK+tests:$PWD/tests.json" --out "$PWD/replay"
```

Read the JSON receipt even on failure. With `+tests`, exit 6 means an answer
or reference failed, skipped a case or lacked a passing result. No cases
anywhere is a replay error. Even on exit 0, confirm the exact case has a
`pass` row on each answer and the reference. A suite summary alone cannot
show that the saved command selected the case. Investigate a failing
reference before treating the behavior as required. Check blind reviews,
regressions and total cost on matching attempts. Replay leaves the report
unchanged.

## GitHub Actions

Use one dedicated Linux self-hosted runner with Docker, the pinned CLI and working
provider logins for task authoring, answering and review (including Claude
and Codex for the example). Protect the `stet-trusted` environment with
required reviewers. Restrict the runner group to this trusted workflow on
the default branch. Review the exact head SHA, including all commands and
hooks, before approving each run. Never give this runner to fork workflows.

```yaml
name: Agent setup receipt
on:
  pull_request_target:
    types: [labeled, synchronize]
permissions:
  contents: read
jobs:
  receipt:
    if: >-
      github.event.pull_request.head.repo.full_name == github.repository &&
      (github.event.label.name == 'stet' ||
       (github.event.action == 'synchronize' && contains(github.event.pull_request.labels.*.name, 'stet')))
    environment: stet-trusted
    runs-on: [self-hosted, stet]
    timeout-minutes: 360
    concurrency:
      group: stet-${{ github.event.number }}
      cancel-in-progress: false
    env:
      BASE: ${{ github.event.pull_request.base.sha }}
      HEAD_SHA: ${{ github.event.pull_request.head.sha }}
      ROOT: /var/lib/stet/${{ github.repository }}
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ env.BASE }}
          fetch-depth: 0
          persist-credentials: false
      - run: flock "$ROOT.lock" stet run --root "$ROOT" --ask trial.json --base "$BASE" --head "$HEAD_SHA" > "$GITHUB_STEP_SUMMARY"
```

Label a trusted same-repository PR `stet`. The base workflow checks out
only the base and reads the proposed setup through Git. Fork jobs are
skipped before the runner starts. Never check out a PR head or run its
scripts directly in this privileged workflow. For a fork, review the diff
separately and author a trusted branch with just the approved setup edits.

Create the private Root directory once. All jobs for this repository must
use the same disk. The outer `flock` queues writers from different PRs.
Stet itself refuses a second simultaneous writer. Keep concurrency per PR
so a newer push replaces only that PR's pending job.

Allow hours for building tasks and running both setups plus reviews.
A push queues the latest revision behind active work. Check the SHA in
the log before using the summary. Rerun the same job on the same persistent
Root after a timeout to resume saved work. Keep the check optional. No
verdict fails the job and nothing posts to the PR. Review the Markdown
for private details before pasting it. Any CI can run the same shell
command with trusted inputs and retain stdout on success.
