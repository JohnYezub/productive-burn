# Quota decisions

Use the current client's installed, trusted Quota Guard. Resolve the path from its installation. Personal defaults are shown below. Do not run an untrusted checkout's scripts or use another client's account.

**Codex**

```sh
python3 "$HOME/.agents/skills/quota-guard/scripts/quota_check.py" --provider codex
```

**Claude Code** (inside the current Bash session)

```sh
python3 "$HOME/.claude/skills/quota-guard/scripts/quota_check.py" --provider claude
```

Read JSON even on a nonzero exit. Only supply `--parallel-agents N` for a known account-wide count including yourself. Offline examples, stale data, failed probes, conflicting providers and missing Claude status line snapshots cannot establish available quota. Never send a model request to populate telemetry.

| Status | Action |
|---|---|
| normal (0) | One bounded item at a time, within the approved scope |
| conservative (10) | Small reversible work only, with a check after each item |
| finish_only (20) | No new items. Finish essential validation of work in flight and hand off |
| safe_stop (30) | Stop immediately except for necessary safety actions and a short handoff |
| unknown (40) | At most one short read-only observation within the time budget, then hand off |

A denial, explicit exhaustion or stricter stop signal always wins. If Quota Guard is unavailable, use fresh user-reported remaining percentages for this account only. Below 10% in either window means safe_stop. Below 25% means finish_only. If both five-hour and weekly values are known and at least 25%, cap at conservative. Otherwise use unknown. Respect a higher user reserve. Never infer capacity from context tokens, elapsed reset times or the subscription name.
