# Legacy CLI jobs

For Hosted sign-in use `stet auth login --api-base https://app.stet.sh`. Keep pairing codes private.

For a standalone reusable dataset, resume with the same inputs and count only ready tasks.

```sh
stet suite onboard --repo "$REPO" --out "$DATASET_ROOT" --target-ready "$TARGET_READY"
```

[Compare supplied patches](compare-and-checkin.md) · [Configure graders](rules-flow.md)
