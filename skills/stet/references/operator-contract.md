# Legacy report receipts

For an existing v1 run, read `eval_report.v1.json`. Its `decision_receipt`
records the decision, confidence, coverage, and next action. Read the
`trial_context` to confirm the repository, tasks, and comparison inputs.

When the report includes an `interpretation` block, relay each
`must_convey` point, honor the `must_not_claim` limits, and include the
`next_action`. For a performance interpretation, lead with its `points` and
state confidence using the plain odds in `confidence.odds_favor`. Match the
action to the reported confidence tier. Use the [v2 report
flow](../SKILL.md) for v2 Roots.
