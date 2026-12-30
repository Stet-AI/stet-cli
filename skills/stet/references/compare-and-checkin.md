# Supplied patches on a legacy dataset

Put each patch at `<patch-root>/<task-id>/agent.patch`. Keep only trusted, matching validation records alongside it. Stet can reuse those results.

```sh
stet eval compare --dataset "$DATASET_ROOT" --baseline-patches "$CONTROL_PATCHES" \
  --candidate-patches "$CANDIDATE_PATCHES" --task-id "$TASK_ID" --out "$OUT" --json
```

Read the [receipt](operator-contract.md). Supplied patches lack coding costs and trajectories.
