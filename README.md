# Productive Burn

![Productive Burn banner](assets/banner.png)

Use a spare 20 minutes to find a missing regression test, check a quickstart guide or prioritize a backlog. Productive Burn gives **Codex** and **Claude Code** a time budget, criteria for choosing useful work and a clear stopping point.

Run it explicitly. By default it reads the project and returns a handoff in chat. It stops early when there is nothing worth doing. [Quota Guard](#quota-and-time) is optional.

## Install

From this repository root on macOS or Linux, run the command for your client. Run both to use both clients.

| Client | Command | Personal skill folder |
|---|---|---|
| Codex | `sh install.sh codex` | `~/.agents/skills/productive-burn/` |
| Claude Code | `sh install.sh claude` | `~/.claude/skills/productive-burn/` |

For project-only use, run `sh /path/to/productive-burn/install.sh claude --project` from the target project root. Substitute `codex` for Codex. The installer creates the corresponding skills directory under the current directory and refuses to overwrite an existing installation.

Start a new session. The installer uses the same [workflow](productive-burn/SKILL.md) for both clients. It includes the Codex invocation policy or adds Claude Code's `disable-model-invocation` field. No settings, global instructions or companion skills are installed. To uninstall, remove only the installed Productive Burn directory after checking for local edits.

## Try a session

**Codex**

```text
$productive-burn Review this repository's backlog for 20 minutes.
Read only. Rank the next three items if enough evidence exists.
Return findings and the next action in chat.
```

**Claude Code**

```text
/productive-burn Spend up to 30 minutes checking the quickstart against the CLI.
Only README.md edits are approved. Verify the correction offline.
Stop if the fix requires code changes.
```

Choose a [mode](productive-burn/references/selection.md) in plain language.

| Mode | Typical result |
|---|---|
| backlog | A short ordered list of tasks with evidence and blockers |
| audit | A specific potential regression with a location and trigger |
| tests | A missing behavior check or an approved regression test |
| docs | A discrepancy between documentation and implementation |
| cleanup | A small reversible change with a verification plan |

The agent ranks up to five candidates by impact, evidence, risk and effort. It works on one at a time. Supply a [previous handoff](productive-burn/references/handoff.md) to skip unchanged work. Writing a report to disk requires an approved destination.

## Quota and time

The final 20% of the session is reserved for checks and handoff. In a 30-minute session, new work stops by minute 24. Time limits guide the agent. No background process can interrupt a long command.

With Quota Guard installed, the skill reads the current client's status. Claude Code needs a fresh status line snapshot for quota-aware work. Without Quota Guard, provide both remaining percentages for the current account. Below 25% in either window, no new tasks start. Below 10%, only essential safety actions and handoff remain. Unknown capacity allows one short read-only observation at most. See [full decision rules](productive-burn/references/quota.md).

This workflow cannot reserve usage or guarantee billing limits. It never requests purchases, resets, deployment or automatic scheduling.

## Example handoff

> **Docs review · 12 of 20 minutes · conservative**\
> The README uses `--output-dir`. The parser in `src/cli.py` accepts only `--out`.\
> Verified by comparing the parser with the documented command. No commands run or files changed.\
> Next action — update the quickstart and verify it against the local CLI.

## Verification and related projects

Run `python3 -m unittest discover -s tests -v` for offline installer and layout checks. These checks do not measure model behavior. See [contributing](CONTRIBUTING.md).

Other independent AI Detox Toolkit projects include [Quota Guard](https://github.com/JohnYezub/quota-guard) for quota checks, [AI Sabbath](https://github.com/JohnYezub/ai-sabbath) for handoffs before a break and [Hard Lock](https://github.com/JohnYezub/hard-lock) for a voluntary local CLI gate.

Independent community project. No affiliation with OpenAI or Anthropic.
