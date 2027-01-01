# Hand a ticket to an agent, up to the merge decision

The agent takes one ticket to a draft PR with a recommendation. A person merges. It uses the team's own agent, repo and CI, and adds no service.

Start with reproductions and missing tests, then clear fixes someone can replay, in a repo whose checks run on a draft PR. Keep a person in from the start when the ticket leaves a product choice open, or when the failure can't be reproduced where the agent runs.

## Set it up

Add this to the instruction file the agent reads, as its own commit, so one revert removes it. Change the review command to the team's agent. Ask before committing. A session that is already running won't see the edit, so commit it before the next ticket starts.

```md
## Taking a ticket to a merge decision

When asked to take a ticket to a merge decision, record the starting commit. Push the tested fix on a topic branch and open one draft PR. Leave merging to a person.

- Replay the ticket as written on the starting commit and on the patch. Check the result the user depends on, including what gets selected or saved. If it needs a condition the ticket doesn't mention, say so first.
- Before review, save your own merge or hold verdict and list your open doubts: what you assumed, couldn't run or left out, and what each could break.
- Run one review in a fresh session. Give it the ticket, repo, diff and that list. Ask it to look for its own faults first, including two realistic cases you didn't try, and to prove each by running it. It leaves files unchanged.
- Once a fault is confirmed, look for the same cause everywhere else the change touches. Put corrections in a separate commit. Compare each one with the starting commit and every earlier version, on the ticket, the findings and an ordinary case.
- If a correction changes behavior, have a fresh session check that edit. Don't order another general review.
- Read CI for the current commit. A pending or unavailable check is unverified.
- Recommend merge, hold or decision needed on the draft. Show what happened before and after, one command that runs the check from a clean checkout, what each review found, and what is simulated, temporary or unverified. Hold while an open doubt could still make the ticket's own steps fail.
```

## Judge the result

Run the ticket's steps yourself on the first few drafts, even with CI green and a clean review. On the first two tickets we tried, the agent recommended merging both, and a fresh reader who ran the change found a fault in each. On the third it correctly held a fix for a fault it couldn't reproduce. That is three tickets in one repo, so it shows where to look, not how often it happens.

Keep the fresh reader for now. We twice asked the author of a patch with a known fault to look at it again, and both times it would have merged. Two fresh readers also missed that fault, but each found another and said to fix it first.

Keep a line per ticket: agent and CI time, the minutes people spent, what each review found that nothing else did, and whether the draft came back. Cut a review only when that record shows it adds nothing. Comparing the agent's verdict from before the review with its final one shows what the review changed. To see what a review changed on saved work, reopen the author as described in the main skill.
