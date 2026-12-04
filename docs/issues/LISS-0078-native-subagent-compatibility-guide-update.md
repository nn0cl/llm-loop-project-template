# LISS-0078: native-subagent-compatibility-guide-update

## Metadata
- Local issue ID: LISS-0078
- Status: done
- Phase: docs-only Architecture Path
- Type: docs
- Priority: medium
- Initial planning size: M
- Current planning size: M
- Owner/agent: Implementer
- Related branch: codex/native-subagent-loop-support

## Summary
Update `docs/collaboration/native-subagent-loop-compatibility.md` per
case-0006's closed research: new assessment date, Codex/Claude Code
narrative deltas, the Grok Build source-domain migration, and corrected
source URLs. No template or guide-structure change; no live-status cell
changed.

## Acceptance Notes
Guide states a 2026-12-03 assessment date alongside the original
2026-10-01 one; every newly cited source resolves; every changed passage
traces to a line in case-0006/evidence/research.md; the per-stage matrix's
live-status column is untouched; `scripts/check-contract-consistency.py`
and `git diff --check` both pass.

## Dependencies
- Parent: WP-0028
- Depends on: closed case-0006 / LISS-0077
- Blocks: Preflight, work-plan review

## Decisions Not Settled
None beyond what DA-2026-12-03-01 already defers (a future fixture run
against the two newly identified candidates).

## Context
Included: case-0006/evidence/research.md, the existing compatibility
guide, DA-2026-10-01-01, DA-2026-12-03-01. Omitted: application code,
private account data.

## AI Planning Records
AIP for this item is the same session that produced case-0006; no separate
record, consistent with case-0005/LISS-0075's practice for a docs-only
Implementer step of this size.

## Verification
`python3 scripts/check-contract-consistency.py --repo .` and
`git diff --check`, run after the guide edit; output recorded in the work
plan's Preflight section and the implementation trace.
