# Backlog item: item-0024-native-subagent-compatibility-refresh

## Metadata

- Item ID: item-0024
- Title: Refresh the native subagent loop compatibility assessment with current (December 2026) tool state
- Status: promoted
- Created: 2026-12-03
- Updated: 2026-12-03
- Priority hint: medium
- Suggested planning size: M
- Owner/agent (optional): unassigned
- Active persona at intake: Planner
- Operating path: Architecture Path, docs-only

## Summary

The Director asked for an update reflecting recent AI-solution trends and
directed it at the `codex/native-subagent-loop-support` branch. Item-0023's
compatibility assessment (`docs/collaboration/native-subagent-loop-compatibility.md`)
is dated 2026-10-01 and its covering agreement (DA-2026-10-01-01) and work
plan (WP-0027) are already closed, so this is a new, narrower item: re-check
the same six tools' official documentation for dated changes since
2026-10-01 and update the guide where the research actually grounds a
change. It does not reopen WP-0027, does not add new tools, and does not
claim any new live/Verified status.

## Why it might matter

A reusable compatibility guide that silently goes stale is worse than one
that states its own assessment date, because a reader has no way to tell
the difference without independently re-checking six vendors' docs. Codex
alone moved roughly twenty CLI releases (0.153.4 to 0.173.0) in the two
months since the last check; Claude Code's changelog, unreadable at the
time of case-0005 (binary absent from PATH), is now a large documented
surface that the guide never mentions.

## Known constraints

- Same boundaries as DA-2026-10-01-01: free/zero-mandatory-spend, existing
  billing environment only, no new tools added to the comparison, no
  change to Director closing checkpoint or Reviewer separation, no claim
  of live/Verified six-tool certification.
- Scope is a refresh of existing content, not a new fixture run: no
  disposable native probe is required or authorized by this item.
- The compatibility guide is a `docs/collaboration/*` contract file:
  independent Reviewer approval is mandatory, never self-approval.

## Evaluation requirements

For each of the six tools, record: the official source(s) checked, the
retrieval date, which dated entries (if any) since 2026-10-01 bear on the
existing eight-stage matrix, and whether any previously cited source URL
moved or became unreachable. State explicitly where coverage is incomplete
(a page too long to read in full, a blocked fetch) rather than treating an
unread window as a confirmed absence of change. Update only the passages
the research grounds; leave every live-status cell (Unknown until a
fixture runs) unchanged, since a documentation delta is not a fixture run.

## Uncertainty

- [ ] Spec can be written now
- [x] Spike required first (which passages actually need updating cannot be
  known without re-checking six external doc sets)
- [ ] Human decision required beyond the existing closing checkpoint

## Director approval

- Date: 2026-12-03
- Decision: promoted.
- Director statement (this session): request to update the project for
  recent AI-solution trends, directing work at the
  `codex/native-subagent-loop-support` branch; scope confirmed, when asked,
  as "既存6ツールの再調査のみ" (re-check the existing six tools only, no new
  tools, no narrower single-topic focus).
- Scope: documentation refresh of the existing six-tool compatibility
  guide; no new fixture, no new tools, no billing or architecture change.

## Work-plan close disposition
- Date: 2026-12-04.
- Active persona: Planner, recording the Director close.
- Director statement: "クローズしてPRまで進める".
- WP-0028: closed after independent four-type approval; LISS-0077/LISS-0078
  done.
- Status remains `promoted`: the backlog vocabulary has no `closed` value;
  the promoted work plan is completed.
- Accepted result: the 2026-12-03 refresh of
  `docs/collaboration/native-subagent-loop-compatibility.md`. No live-status
  cell changed; no new fixture run.
- Remaining live-fixture and partial-coverage gaps remain deferred; this
  close authorizes publication of the completed refresh, not additional
  implementation.
- PR: https://github.com/nn0cl/llm-loop-project-template/pull/25 (existing
  PR for this branch; the refresh commit was pushed to it rather than
  opening a second PR).

## Links

- Prior item: [item-0023](item-0023-native-subagent-closed-loop-support.md)
  (closed work plan WP-0027; its assessment is the 2026-10-01 baseline this
  item updates).
- Prior agreement: [DA-2026-10-01-01](../collaboration/agreements/2026-10-01-native-subagent-loop-support.md)
  (boundaries remain authoritative; this item's own agreement only adds the
  refresh scope).
- This item's agreement: [DA-2026-12-03-01](../collaboration/agreements/2026-12-03-native-subagent-compatibility-refresh.md)
- Spike case: [case-0006](../spike/case-0006-native-subagent-compatibility-refresh/case.md)
- Work plan (when promoted): [WP-0028](../work-plans/WP-0028-native-subagent-compatibility-refresh.md)
- Local issues: [LISS-0077](../issues/LISS-0077-native-subagent-compatibility-refresh-research.md),
  [LISS-0078](../issues/LISS-0078-native-subagent-compatibility-guide-update.md)
- Target document: [native-subagent-loop-compatibility.md](../collaboration/native-subagent-loop-compatibility.md)
