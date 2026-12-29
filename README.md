<p align="center">
  <img src="assets/stet-mark.svg" width="64" height="64" alt="Stet logo">
</p>

<p align="center"><strong>Test coding agents on your own repo</strong></p>

# Find out whether a change to your coding agents helps

You are about to change a model, an `AGENTS.md`, a skill or a hook. Stet runs
today's setup and the changed one on tasks made from your repository's own
merged work, then shows you what each did: hidden tests, reviews of the
patches, cost and time, task by task.

You ask your coding agent in plain words. It runs Stet and reads the result.

For a private repository, open [Stet Hosted](https://app.stet.sh/) and choose
**New test**. Where GitHub Actions is available, your agents can run on a
fresh GitHub VM while Stet builds and tests the code. Review the
[subscription setup](skills/stet/references/comparisons.md#use-a-subscription-from-github-actions)
before approving the workflow. GitHub runner minutes and provider charges
are separate from the Stet spending cap.

## Install

**1. The CLI**, on macOS or Linux (x86_64 and arm64):

```sh
curl -fsSL https://raw.githubusercontent.com/Stet-AI/stet-cli/main/install.sh | sh -s -- --version v0.15.0
```

It installs to `~/.local/bin`; add that to your `PATH` if `stet --version` is
not found.

**2. The skill**, which teaches your coding agent to use it:

```sh
npx skills add https://github.com/Stet-AI/stet-cli.git --skill stet --all
```

**3. The Python SDK**, only if you want to analyse results yourself (Python
3.11+):

```sh
python -m pip install --pre stet-sdk
```

For a full local evaluation, start Docker and sign in to the agent you use.
On a Mac you can also replay one fix in a trusted checkout without Docker.
Ask your agent to verify the example before starting the comparison. This
quick replay uses a private check. Choose a full evaluation for blind review.

## Ask

In the repository you want to test, ask your coding agent, for example:

> Use Stet to test whether the edit I just made to `AGENTS.md` helps. Tell me
> the likely cost and time, then start.

> Use Stet to compare the model we use today with a cheaper one on our own work.

> Use Stet to check the change you just finished for mistakes.

## Read the result

The report opens on your question and what the agents did, then goes task by
task. Tests and reviews are shown side by side, including where they disagree.
Ask your agent anything the report leaves open: it can export every patch, test
result and review as files, or load the result in Python:

```sh
stet render board --root ROOT --report REPORT > board.json
```

```python
import stet
left, right = stet.open("board.json").snapshot().setups
```

A result covers the tasks that ran, on your repository, with those setups. A
few tasks can show you a mistake worth fixing; they rarely settle which setup is
better overall, and the report says so.

## What leaves your machine

- **A local test** keeps its tasks, patches and report on your machine unless
  you publish them with `stet render report --share`.
- **The model providers you use** receive task instructions, repository code,
  patches and test results, as they do when you use a coding agent.
- **A Hosted test** (`stet run --hosted`) runs on Stet's servers, which fetch
  the repository. It needs a Stet account.
- **When you are signed in**, some commands send Stet a usage event tied to your
  account: the command, models, output directory's name, and whether it failed
  and why. A first result can prompt an email from us. There is no opt-out yet.

## Guides for the earlier `stet eval` workflow

These guides cover the earlier commands, which are still available.
On Windows on amd64, install the earlier workflow with
`irm https://raw.githubusercontent.com/Stet-AI/stet-cli/main/install.ps1 | iex`.
The comparison workflow and agent skill above require macOS or Linux.

[Quickstart](BETA_QUICKSTART.md) · [Prompt cookbook](PROMPT_COOKBOOK.md) ·
[How it works](ONBOARDING.md) · [Troubleshooting](TROUBLESHOOTING.md) ·
[Changelog](CHANGELOG.md)

The install script and agent skill are available under the [MIT License](LICENSE).
The distributed Stet binary is governed by the [Stet Binary Terms](TERMS.md).
