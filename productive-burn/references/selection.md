# Select one useful item

| Mode | Look for | Verifiable outcome |
|---|---|---|
| backlog | Existing tasks with concrete acceptance criteria | Ordered shortlist with blockers and a first action |
| audit | Recent changes, error paths and user-visible regressions | File and symbol, triggering condition, observed or plausible consequence |
| tests | A behavior change that could escape current coverage | Missing case with expected output, or an authorized focused regression test |
| docs | Documented commands that disagree with code | Exact discrepancy, or a checked correction within approved files |
| cleanup | A small, reversible source of maintenance cost | Evidence of duplication or dead logic, plus checks needed before removal |

Drop candidates outside scope, requiring unavailable permission or too large to verify. A risky fix can still be reported as a read-only finding. Never run a deployment or expand permissions to improve the score.

Score each remaining candidate with **impact + evidence − risk − effort**.

- Impact 1–3. Cosmetic friction, recurring engineering cost, or blocked work / incorrect behavior.
- Evidence 0–2. Unverified lead, direct source evidence, or reproducible failure.
- Risk 0–2. Observation only, isolated reversible change, or cross-cutting behavior.
- Effort 0–2. Up to one quarter, up to half, or more than half of remaining selection time including checks.

Prefer stronger evidence, then lower risk on ties. Skip nonpositive scores and unsupported speculation. Use fewer candidates if one already meets the user's request.

Example for a docs session with edits allowed. A broken quickstart command reproduced locally scores 3 + 2 − 1 − 0 = 4. A style rewrite affecting several pages scores 1 + 1 − 1 − 2 = −1. Fix and check the command, then stop if nothing else qualifies.
