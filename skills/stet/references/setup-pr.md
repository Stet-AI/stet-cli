# Compare committed setups

Use a full clone with an origin. Each revision supplies one setup in the same tracked Ask. The base controls sampling and attempts. Preview with:

```sh
stet run --root "$ROOT" --ask trial.json --base "$BASE" --head "$HEAD_SHA" --inspect
```

Review omitted paths. Include custom files with repeated `--setup-path`, including both names of a rename. Remove `--inspect` only after approval.

## Try your own commit on a saved report

Set `board_report` on the base, match its control and repeats, omit task counts and reuse the original Root. Check `selected_tasks` and `answer_reuse`. Saved tasks may still need new answers.

## Prune instructions after a model upgrade

Without a branch, use `overlay.files` for the original file and the same file minus one rule. Check whether agents received and followed it. Compare the sessions, patches, regressions and cost. Review `setup.patch` before applying.

### Test whether the agent can discover a command

Set `withhold_recipes` on both setups. Verify `supplied_recipes` in the answers. Other repository files can still supply hints.

## Recheck a behavior the suite missed

See `stet help replay`. Confirm the named case ran on the intended answers and reference. Replay leaves grades unchanged.

## GitHub Actions

Use trusted revisions only. Review hooks and commands before granting runner access. Keep a persistent private Root with one writer at a time.
