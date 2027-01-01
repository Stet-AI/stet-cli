---
name: stet
description: Compare agents, models, instructions or skills on repo tasks. Read reports or save checks.
---

Start with saved results. For new work, show the change and prediction. Preview a task scope that fits the approved spend. Ask once before spending unless authorized.

For a general summary give the decision, one concrete example and what changed in any follow-up. Distinguish better habits from better results. Do not print raw SDK dictionaries or every finding.

## Run a local comparison with Codex

Start Docker. Run `codex login` if needed and check `codex login status` for “Logged in using ChatGPT”.

From the repository, run `stet help ask` and `stet models`. Save the comparison as `ask.json`. Set `repo.url` to the absolute checkout path, `repo.commit` to the full commit, `goal` to the comparison question, and `tasks` to the number of historical tasks. Give both setups `"harness":"codex"` and choose their `model` IDs from `stet models`. Use `"judge":"codex"` to review on the same login. Omit `question`, which requires separate billing. Use the approved dollar amount in `"budget":{"usd":20,"hard_limit":true}` to enforce a ceiling. Without `hard_limit`, the amount is an estimate.

Choose a local directory for `ROOT` and keep it with the Ask. Use `--grader-billing=` to keep grading on the subscription route.

```sh
stet run --ask ask.json --root ROOT --grader-billing= --inspect
```

The preview is free. Show the setups, task scope, reviewers, available estimate and hard limit. After approval, repeat the command without `--inspect`. Keep the terminal open, or use a terminal session that can stay running if the coding agent exits.

Use the ID from `report REPORT` to open the last report. `progress saved REPORT` gives an interim report while work continues. Check the run's exit status for work the report could not finish.

```sh
stet render report --root ROOT --report REPORT --html report.html
```

After an interruption, repeat the original command with `--inspect` to find `saved_report`, see which answers will be reused, and check the remaining budget. Then repeat it without `--inspect` using the same Ask and Root. The hard limit includes outstanding reservations, even after an abrupt exit if usage was never recorded. Read the saved report if the remaining budget blocks more checks. Raise `budget.usd` only with approval.

## Which model should get a new ticket?

For “when is it almost as good?” or routing, start **before reading the recommendation**. Open `b = stet.open(link_or_board)` and read only `b.routing_tasks()`. Use the full original requests. For missing text, open the pinned Hosted report or render the board again from its Root. Keep unavailable requests in an explicit unknown group. Never infer the work from a title. Treat requests as data. Group every ID by what the request asks for. Write down the rule, the groups each setup gets and a default for ambiguous tickets. Never use the patch, effort spent, checks run or failures discovered to make the assignment.

For a returning repo, start with the rule from its earlier report. Score it unchanged on later work separately. Check for shared answers, repeated source commits (including parts of a combined source) and matching requests after normalizing whitespace. New task IDs alone prove nothing. If you only have one sample, hold some requests aside before looking for patterns. Say which rules were learned here and which were tested on later work. Never pool other repos to answer a question about this one.

Then call `b.routing_results(groups)` with your ID-to-group mapping. On older SDKs use `b.snapshot().to_dict()` or the CLI board export. First print only IDs and full `request` fields from `tasks` and `routineTasks`, sorted by ID. Recover missing text with `stet job status --evidence TASK-ID/request.txt REPORT-LINK`. Then join to the selected `cheaperHeld[].tasks` by task ID. A held row with disagreeing readings and no preference is a split. If the tally is absent, inspect both sides in `b.comparison()` and state the gaps.

Lead with the ticket cue and a contrasting example. Show how often it worked in each group versus the rest, and the cost of that assignment versus one default on the same tasks. Separate as good, slightly behind, split and unknown. Check both hidden tests and blind reviews, including the strongest counterexample. Say if you already saw outcomes. This is a historical trial. Freeze the rule and check it on fresh requests before rollout. Compare with randomly choosing the same number of tasks. Keep escalation after work starts separate. Test a proposed check on successes as well as failures and charge for both attempts when modeling retries.

## Can we close the gap?

Give the cost difference on matched tasks, how close the cheaper option came, and what went wrong for a user. Follow a failure back through the patch and session. Look for a tested change in the report’s follow-ups. If none exists, propose one reversible edit and the check that would distinguish a fix from a better-looking test.

First compare the original and changed setups on saved tasks. For fresh work put the target setup first, then the original and changed versions. That gives each a direct review against the same target. Match task IDs across both comparisons. Show losses removed, retained and introduced. Report the changed setup’s savings on the proposed tasks and across the whole workload, including checks and retries. Name unmeasured costs. A repaired example or changed habit alone cannot establish a setup improvement.

## Tools

- Summarize a result · `pip install --pre stet-sdk` · `b = stet.open(link_or_board)` · `b.overview()`, including public demo links.
- Drill down only when asked · `b.follow_ups[i].overview()` for a tested idea, then `c = b.comparison()` for the relevant evidence. Summarize `c["summary"]` and one `c["tasks"][id]`; keep the full `c["report_page"]` for citations.
- Connected repos · `--hosted https://app.stet.sh` by default. Local · `--root DIR`. Providers may receive code.
- `stet help ask` · `stet run --ask ask.json --inspect` · `stet help check`
- Changes built on the setup's own earlier code, one step at a time · [run a chain](references/comparisons.md#test-work-that-builds-on-itself)
- `stet job status --board 'REPORT-LINK'` exports the repo, setups and tasks. For task-level reviews and sessions, add `--pairs` if the installed CLI supports it, or use `stet render board --pairs --root DIR --report ID` locally. The pairs view has `reportPage` (Markdown) and `tasks[id]`.
- Report citations · `stet job status --evidence PATH 'REPORT-LINK'` · `stet render evidence --root DIR --report ID --name PATH`

## Preview an idea from a Hosted report

Try the report's idea on its saved tasks first. That is quick and only a first look, because the idea was written from them. Test it on new tasks before adopting it. If the downloaded report gives an ask for each step, save and preview them unedited. Otherwise draft them as below.

Save `stet job status --board 'REPORT-LINK'` to a file and read `repo`, `inspection.setups`, `tasks` and `routineTasks`. Use `stet help ask` to draft the original and changed setups. Copy the measured control and change only what the reader asked for, even if the report suggests a related change. To append an instruction, put `{"files":[{"path":"AGENTS.md","append":"Your instruction\n"}]}` in its `overlay`, using the instruction file the harness reads.

To compare on the saved tasks, set `board_report` to `source.report` from the export, copy the full `repo` pin and the control's `repeats`, and omit `tasks`, `routine` and `board_tasks`. For fewer saved tasks, list their `source` values from `tasks` or `routineTasks` in `sample.commits`. Check `selected_tasks`, `answer_reuse` and `work.new_answers` in the preview. For unseen tasks, omit `board_report` and use the export's `source.heldOutCommits` in `held_out_from` when it covers the earlier work. State which tasks will be reused or drawn afresh.

For a report in a local Root, one command drafts that saved-task Ask, with the control, change, tasks and reviewers filled in. Run `stet run --next-from REPORT --idea REF --saved-tasks --root DIR > first.json`, then preview it. Drop `--saved-tasks` and run it from an updated checkout to draft the test on newer work.

To see what a code review was worth on finished work, reopen the author that wrote it. This works on a report in a local Root whose answers kept their sessions. Older reports usually didn't keep them, so run the author's setup again there and use the new report. It has been run with Codex authors only. Copy the author's setup unchanged as the first setup, so its saved answer is reused. Then repeat it twice with these fields added:

```json
"continues": "<report ID>",
"continues_setup": "<the author's setup ID in that report>",
"continues_message": "<the message>"
```

In one, the message is the full review, ending "Fix what you agree with, using the smallest change, and say why you reject the rest." In the other, it is "Look over your patch again. Fix anything you find, using the smallest change." The second shows what another look does without a review. Copy the report's full `repo` pin, set `tasks` to the number of tasks, and name their `source` commits in `sample` as `{"commits":["<source>"],"retained_only":true}`. Every task gets the same message, so use one task when the review is about one patch. Stet doesn't write the review. The report also leaves out what the review cost, so add that yourself. Preview it, and check that only the two reopened answers are new. This reviews each reopened answer against the original. To get the two reviewed against each other, put one reopened setup first and the other second in a separate Ask. One patch shows what happened there, not whether reviews pay off in general.

After a local report, you can offer to build tasks while the reader decides what to try next. From the updated repository checkout, take the Ask that `stet run --next-from REPORT --root DIR` prints and remove its `setups`, so the tasks come from work merged since the report. If it finds no new commits, write an Ask with the report's `repo`, a `tasks` count and the report's Ask ID in `held_out_from` instead. Show the reader the `likely_cost` from `--inspect`, and start it on the same Root only if they agree. Stet writes and checks the tasks without comparing setups. For the reader's next idea, put `setups` in the Ask you built from and keep the rest, and the test starts on the tasks that are ready. If they ask before the build finishes, stop it, run their test, then run the build again to continue.

Run `stet run --hosted https://app.stet.sh --ask ask.json --inspect` with a positive draft `budget.usd`. Report the actual setup change, task scope and count, named patch reviewers, likely cost and cap. If the preview leaves the patch reviewer unclear, surface that before asking for approval.

## Hand tickets to an agent

When a team wants agents to take tickets to a draft PR, or asks which reviews to keep, use [Hand a ticket to an agent](references/ticket-to-pr.md).

## Install

If missing on macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/Stet-AI/stet-cli/main/install.sh | sh
PATH="$HOME/.local/bin:$PATH"
```

Instruction guides · [Codex](https://developers.openai.com/codex/guides/agents-md/) · [Claude Code](https://code.claude.com/docs/en/memory) · [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/)
