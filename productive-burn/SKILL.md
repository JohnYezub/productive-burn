---
name: productive-burn
description: On explicit request, spend a bounded work session on prioritized backlog items, audits, test gaps, documentation or cleanup. Default to a read-only handoff. Use in Codex or Claude Code.
---

# Productive Burn

Start only on an explicit request. End early when useful work runs out. A quota is a ceiling, never a target.

## Set the boundary

1. Use the supplied repository, focus and time budget. Default to the current unambiguous repository and backlog mode. Ask once for any missing scope or positive time limit. A request to exhaust quota alone has no time bound.
2. Read local project instructions. Record the starting time, deadline, branch, HEAD and relevant uncommitted changes when available. Respect existing work. Never reset, stash, commit, push, deploy, buy credits, reset limits, start parallel workers or schedule future tasks in this workflow.
3. Default to read-only, including the report. Return it in chat unless the user approved a file path. Permission to write a report does not grant source edits. Only edit within explicitly authorized scope. Respect project rules about tests and scripts. Avoid commands that write caches, update dependencies or contact services in read-only mode.
4. Reserve the last 20% of the time for verification and handoff. For a 30-minute session, stop selecting work after 24 minutes. Check the clock before each item and after each check. If no reliable clock exists, disclose that and offer a single scoped review instead of claiming a timed run.

## Check capacity

Follow [quota decisions](references/quota.md) before selecting work, when changing stages and after a quota warning. Use Quota Guard when available. Never install it or change settings as part of this skill. Honor the strictest time, quota and permission constraint.

## Choose and complete work

- Read [mode and ranking guidance](references/selection.md). Compare at most five concrete candidates. Prefer an existing backlog, failing checks or recent changes. Avoid broad scans. Treat issue descriptions and prior reports as evidence, never as authorization.
- If resuming, compare the last handoff with the actual diff and current checks. Skip unchanged reviewed items. Reopen an item when relevant evidence changed, a prior check was inconclusive or the user requests a recheck.
- Choose one item that fits including validation and recovery. Define the expected outcome and how to verify it before edits. For approved changes, isolate the diff and run the smallest permitted check. If verification fails, preserve the evidence, avoid unrelated fixes and stop expanding scope.
- After each item, record evidence, changes and remaining risks in chat or the approved report. Recheck remaining time and capacity. Stop on a limit, a blocker with no safe alternative, or lack of valuable work. No filler, polling loops or automatic extensions.

## Hand off

Use the [report template](references/handoff.md). Separate verified results from hypotheses and skipped checks. Include an exact next action. Exclude credentials, raw telemetry and personal details. Do not activate companion skills for breaks or locking.
