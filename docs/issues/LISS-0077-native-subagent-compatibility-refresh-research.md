# LISS-0077: native-subagent-compatibility-refresh-research

## Metadata
- Local issue ID: LISS-0077
- Status: done
- Phase: phase-0-design
- Type: spike
- Priority: medium
- Initial planning size: M
- Current planning size: M
- Owner/agent: Planner
- Related branch: codex/native-subagent-loop-support

## Summary
Execute the corresponding task in DA-2026-12-03-01 and WP-0028: re-check
the six tools' official documentation for dated changes since 2026-10-01.

## Acceptance Notes
Per-tool source/date/coverage-gap record; explicit statement of what could
not be read; case-0006 closes with exactly one next action.

## Dependencies
- Parent: WP-0028
- Depends on: approved item-0024
- Blocks: LISS-0078

## Decisions Not Settled
Whether to run a new disposable fixture against the two newly identified
candidates (Codex agent-tree suspension/recovery; Claude Code's hook/
worktree surface) is deferred to a future item, per DA-2026-12-03-01.

## Context
Included: case-0005's evidence/research.md baseline, the existing
compatibility guide, six official vendor documentation sources. Omitted:
private account exports, application data, paid API calls.

## AI Planning Records
Single-session Planner research via six parallel `web-fetch` subagent
dispatches plus one retry; no separate AIP record, consistent with
case-0005's own practice for a bounded research task of this size.

## Verification
Primary sources retrieved by six `web-fetch` subagent dispatches (one
retried after a blocked URL) on 2026-12-03; findings, verbatim/summary
markers, and explicit coverage gaps recorded in
`docs/spike/case-0006-native-subagent-compatibility-refresh/evidence/research.md`.
case-0006 closed with exactly one next action: LISS-0078 updates the
compatibility guide only where the research grounds a change. This is
research completion, not a live-fixture or Verified-status claim.
