# Work Plan: Native subagent compatibility refresh

## Goal
Re-check the six-tool native subagent compatibility assessment against
current (December 2026) official documentation and update the guide only
where the research grounds a change.

## Scope
In: DA-2026-12-03-01. Out: new tools, a new disposable fixture, paid/
hosted orchestration, runtime code, authority changes, reopening WP-0027.

## Issue Graph
| Issue | Status | Initial size | Current size | Planning record | Depends on | Blocks | Branch |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LISS-0077 | done | M | M | this session | approved item-0024 | LISS-0078 | codex/native-subagent-loop-support |
| LISS-0078 | done | M | M | this session | closed case-0006 | preflight | codex/native-subagent-loop-support |

## Recommended Order
Research (case-0006) -> close case-0006 with one next action -> guide
update -> deterministic preflight -> separate Reviewer -> Director
checkpoint.

## Current Next Issue
None. LISS-0077 and LISS-0078 are done; preflight and review follow below.

## Preflight Validation
Implementer, docs-only Architecture Path. Result: pass.

```text
$ python3 scripts/check-contract-consistency.py --repo .
contract consistency: all checks passed

$ git diff --check
(no output)

$ git status --short
 M docs/collaboration/native-subagent-loop-compatibility.md
?? docs/backlog/item-0024-native-subagent-compatibility-refresh.md
?? docs/collaboration/agreements/2026-12-03-native-subagent-compatibility-refresh.md
?? docs/collaboration/traces/2026-12-03-native-subagent-compatibility-refresh.md
?? docs/issues/LISS-0077-native-subagent-compatibility-refresh-research.md
?? docs/issues/LISS-0078-native-subagent-compatibility-guide-update.md
?? docs/spike/case-0006-native-subagent-compatibility-refresh/
?? docs/work-plans/WP-0028-native-subagent-compatibility-refresh.md
```

Scope: one contract-file edit (compatibility guide) plus new backlog/
agreement/work-plan/issue/spike/trace records for this refresh; no other
file touched. Case-0006 closed with exactly one next action, already
executed. No plan-owned open review findings identified. Independent
review required after this pass, same as WP-0027.

## Review Summary Packet
- Agreement: docs/collaboration/agreements/2026-12-03-native-subagent-compatibility-refresh.md
- Acceptance: docs/issues/LISS-0077-native-subagent-compatibility-refresh-research.md,
  docs/issues/LISS-0078-native-subagent-compatibility-guide-update.md,
  docs/backlog/item-0024-native-subagent-compatibility-refresh.md
- Changes: docs/collaboration/native-subagent-loop-compatibility.md
- Evidence: docs/spike/case-0006-native-subagent-compatibility-refresh/case.md;
  evidence/research.md
- Producer trace: docs/collaboration/traces/2026-12-03-native-subagent-compatibility-refresh.md
  is audit metadata, not Reviewer justification.
- Reviewer scope: whole WP-0028, four typed approvals; independently rerun
  deterministic checks; artifact-only input, no fork/transcript.
- Falsification targets: see DA-2026-12-03-01.
- Limitations: Grok Build changelog unreadable (403/404 on every official
  URL tried); Cursor coverage gap 2026-11-07 through 2026-12-03; several
  Codex/Claude Code entries are summary-only, not verbatim; no new fixture
  run, so every live-status cell is unchanged.
- Next action: fresh separate-context Reviewer.

## Work-Plan Review
Approved in all four types (specification conformance, phase correctness,
boundary conformance, evidence sufficiency) by a fresh, separate-context
Reviewer who independently re-ran both deterministic commands and
independently re-fetched every newly cited source from the live web rather
than trusting the producer's trace or evidence file.
Record: [2026-12-03-wp-0028-native-subagent-compatibility-refresh-review.md](../collaboration/reviews/2026-12-03-wp-0028-native-subagent-compatibility-refresh-review.md).
Seven falsification scenarios searched; none reproduced. Scenarios not
searched (pre-existing, unchanged register entries and matrix rows outside
this refresh's diff; whether the underlying vendor features actually work
as named) are listed in the review record itself.

## Work-Plan Close
- Date: 2026-12-04.
- Active persona: Planner, recording the Director close.
- Director statement: "クローズしてPRまで進める".
- WP-0028: closed after independent four-type approval (see Work-Plan
  Review above); LISS-0077/LISS-0078 done; case-0006 closed with exactly
  one next action, already executed.
- Accepted result: the 2026-12-03 documentation refresh of
  `docs/collaboration/native-subagent-loop-compatibility.md` (Refresh log,
  Stage 7 matrix citations, Codex/Claude Code/Grok Build/Google Antigravity
  prose updates, three new source-register entries). No live-status cell
  changed; no new fixture run; no Verified-status claim added.
- Remaining gaps (Grok Build changelog unreadable; Cursor's
  2026-11-07–2026-12-03 window unread; two untested Stage 7 candidates)
  remain open and are not resolved by this close.
- This close authorizes committing, pushing, and opening a pull request
  for the files listed in Preflight Validation above.
- PR: https://github.com/nn0cl/llm-loop-project-template/pull/25 (the
  existing open PR for this branch; the refresh commit was pushed to it
  rather than opening a second PR, and its description now records both
  WP-0027's original work and this WP-0028 refresh).

## Risks
Documentation deltas are not fixture evidence; two newly identified
candidates (Codex agent-tree suspension/recovery; Claude Code's hook/
worktree surface) remain untested. Grok Build and partial-Cursor coverage
gaps may hide real changes this refresh could not see.

## Verification Plan
See DA-2026-12-03-01. Exact command output stored under this plan's
Preflight section and in the implementation trace.
