# Legacy suite graders

When preflight requests an evaluator, set `eval.grader_ai_model_id` to a supported evaluator in the suite YAML. Configured grading binds its own evaluator. For shell-text grading, set `eval.grader_runtime` to `shell_text` and supply `eval.grader_ai_cmd`.
