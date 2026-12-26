# Legacy suite grader configuration

For a normal instruction or policy comparison, use the [v2 Ask
flow](../SKILL.md). This stanza is for an existing legacy suite with explicit
LLM-backed graders whose preflight requests an evaluator model. Add it to the
suite YAML and replace the placeholder with a supported evaluator model.

```yaml
eval:
  grader_ai_model_id: <evaluator-model-id>
```

A suite using the `configured_grading/v1` default binds its own evaluator.
For a legacy shell-text evaluator, set `eval.grader_runtime` to `shell_text`
and set `eval.grader_ai_cmd` to the evaluator command.
