# Legacy comparison of supplied patches

Use this compatibility path when the patches already exist and you need to
verify them on a sealed legacy dataset. For Stet to produce the patches from
two coding Setups, use the [v2 Ask flow](../SKILL.md).

Place each patch at `<patch-root>/<task-id>/agent.patch`. When stored test
evidence for those exact patch bytes already exists, place the validate
`validation.json` beside it as `<patch-root>/<task-id>/validation.json`; a
completed eval run root may also be passed directly as either patches argument.
Stet reuses a pass/fail tests block whose recorded patch digest matches (or,
for a colocated file without a digest, trusts that file), does not start its
test containers again, and still runs the comparison's judgment lanes. Missing
or mismatched evidence is retested. Set `TASK_ID` to the dataset task ID and
`OUT` to a fresh output directory.

```sh
stet eval compare --dataset "$DATASET_ROOT" --baseline-patches "$CONTROL_PATCHES" \
  --candidate-patches "$CANDIDATE_PATCHES" --task-id "$TASK_ID" --out "$OUT" --json
```

Stet verifies or reuses evidence for both patches on the sealed task and runs
the comparison's configured grading. The coding model, coding cost, and trajectory are
unavailable for supplied patches. Read the resulting
[legacy report receipt](operator-contract.md).
