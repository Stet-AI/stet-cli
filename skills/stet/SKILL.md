---
name: stet
description: Compare agents, models, instructions or skills on repo tasks. Read reports or save checks.
---

Start with saved results. For new work, show the change and prediction. Preview 10+ historical tasks. Ask once before spending unless authorized.

Decide per goal. Weigh gains, losses and blind reviews even on test ties. Show one pair, the strongest exception and what to try. Verify timing in transcripts before claiming what agents knew.

## Tools

- Connected repos · `--hosted https://app.stet.sh` by default. Local · `--root DIR`. Providers may receive code.
- `stet help ask` · `stet run --ask ask.json --inspect` · `stet help check`
- `stet job status --board --pairs 'REPORT-LINK'` · `stet render board --pairs --root DIR --report ID`
- Evidence · `stet job status --evidence 'TASK-LINK'` · `stet render evidence --root DIR --report ID --name CELL/transcript.jsonl`
- Python · `pip install --pre stet-sdk` · `stet.open(link_or_board).comparison()`

If missing on macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/Stet-AI/stet-cli/main/install.sh | sh
PATH="$HOME/.local/bin:$PATH"
```

Instruction guides · [Codex](https://developers.openai.com/codex/guides/agents-md/) · [Claude Code](https://code.claude.com/docs/en/memory) · [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/)
