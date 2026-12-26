# Legacy CLI jobs

The packaged Stet CLI dispatches these commands to its legacy component.
They cover standalone legacy datasets, [supplied patches](compare-and-checkin.md),
and Hosted sign-in. Use the [v2 Ask
flow](../SKILL.md) to compare coding Setups.

## Hosted sign-in

Set `HOSTED` to the production API below, or replace it with a custom API
URL. Keep pairing codes and sign-in links private and out of agent transcripts
and reports.

```sh
HOSTED=https://app.stet.sh
stet auth login --api-base "$HOSTED"
```

## Standalone reusable datasets

For an explicit request to build a reusable legacy dataset independently of
a v2 evaluation, point `REPO` at a local checkout, choose a writable output
directory, and set `TARGET_READY` to the requested count.

```sh
stet suite onboard --repo "$REPO" --out "$DATASET_ROOT" --target-ready "$TARGET_READY"
```

Continue an interrupted build with the same repository, output directory, and
task target. Count ready tasks from the build's recorded outcomes. Candidates
still awaiting proof are outside that count.
