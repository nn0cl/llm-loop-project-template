# Design Agreement: Native subagent compatibility refresh

## Identity
- Agreement ID: DA-2026-12-03-01
- Date: 2026-12-03
- Director: backlog approval for item-0024, this session: a request to
  update the project for recent AI-solution trends on branch
  `codex/native-subagent-loop-support`, with scope confirmed as re-checking
  the existing six tools only (no new tools, no single-topic narrowing).
- Planner / Specifier: this session, acting as Planner.
- Supersedes: none. Continues under DA-2026-10-01-01's boundaries, which
  remain authoritative; this agreement adds only the refresh scope and
  dates below.

## Direction
Re-check the same six tools' official documentation for dated changes
since 2026-10-01 and update the existing compatibility guide where the
research actually grounds a change. Preserve current billing and defer
separately billed cloud/API adoption, exactly as before.

## Scope
In: case-0006 primary-source re-research (official changelogs/docs for
Codex, Claude Code, Cursor, Grok Build, GitHub Copilot, Google Antigravity),
a dated update to `docs/collaboration/native-subagent-loop-compatibility.md`
limited to passages the research grounds, and backlog/issue/work-plan
records for this refresh. Out: new tools, a new disposable fixture or live
probe, new hosted orchestrator, paid API runs, tool installation/upgrades,
standing schedulers, changes to human approval authority, changes to the
per-stage matrix's live-status column (remains Unknown until a fixture
runs), and any claim of six-tool live certification.

## Plan
| Task | Persona | Phase | Acceptance | Verification |
| --- | --- | --- | --- | --- |
| LISS-0077 / case-0006 | Planner | phase-0-design | Six-tool re-check, dated findings, explicit coverage gaps, one next action | Source retrieval, evidence file |
| LISS-0078 | Implementer | docs-only Architecture Path | Guide updated only where grounded; source register dates/URLs corrected | Contract checker, `git diff --check`, link/date spot-check |
| Preflight | Implementer | Preflight | Recorded outputs and scope | Deterministic commands |
| Whole-plan review | Reviewer, fresh artifact-only context | Review | Four typed approvals and falsification grounds | Independent rerun and review record |

## Specifications
Documentation-only; no runtime implementation, no application behavior
change. No production code or Red/Green phases are needed. This refresh
does not reopen WP-0027 and does not change the per-stage matrix's N/A/U/X
support-type column except where a specific new primitive is named in the
research log; it never changes the live-status (Unknown-until-fixture)
column.

## Boundaries
DA-2026-10-01-01, ADR 0016/0017, and the WP-0027 Director close remain
authoritative. This agreement does not reopen them. The compatibility guide
is a `docs/collaboration/*` contract file: independent review is mandatory,
never producer self-approval. No secrets or account exports. A source URL
that now redirects or 404s is recorded as a register change, not treated as
proof a capability was removed.

## Settled Ambiguities
- Scope of "recent trends": confirmed via an explicit question to the
  Director as the existing six tools only, re-checked against their own
  current docs; not an open scan for new entrants.
- Unreadable sources (Grok Build changelog: 403/404 on every official URL
  tried; Cursor changelog: no entry found past 2026-11-06): recorded as an
  explicit coverage gap in case-0006, not papered over with an inferred
  "no change."
- A documentation delta (a new changelog entry) is evidence for the
  Inferred column only; it never promotes a cell to Verified, which still
  requires a recorded fixture run.

## Deferred Questions
Whether to run a new disposable fixture against the newly identified
candidates (Codex 0.171.0 agent-tree suspension/recovery; Claude Code's
now-readable hook/worktree surface) is deferred to a future item; this
agreement authorizes documentation only.

## Verification
`python3 scripts/check-contract-consistency.py --repo .`; `git diff --check`;
spot-check that every new source URL cited resolves to the status reported
in case-0006/evidence/research.md. Persist command output in case evidence
and the implementation trace.

## Falsification Criteria
False release dates or version numbers; a cell promoted to Verified without
a recorded fixture run; an unread coverage gap presented as a confirmed
absence of change; a redirected/unreachable source cited as if still live
at its old URL; WP-0027 or DA-2026-10-01-01 treated as reopened; Director
close bypassed for this new, separate work plan.

## Agreement
- [x] Director: this session's request plus the confirmed scope answer
  above, under ADR 0016 Rule 2, parallel to item-0023's precedent.
- [x] AI: this bounded documentation-refresh plan is executable without
  further guessing; unreadable sources remain explicit limitations, not
  implementation premises.

## Reopening Log
None.
