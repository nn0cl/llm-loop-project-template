# Spike Case: Native subagent compatibility refresh

## Metadata
- Case ID: case-0006
- Status: closed
- Created: 2026-12-03
- Closed: 2026-12-03
- Owner/agent: Planner, root with parallel read-only web-fetch children
- Related work plan: WP-0028
- Related local issue: LISS-0077
- Related backlog item: item-0024
- Supersedes: none; continues case-0005 under the same boundaries

## Question
Two months after case-0005's 2026-10-01 assessment, which parts of
`docs/collaboration/native-subagent-loop-compatibility.md` are stale enough
(new releases, new documented primitives, a moved source URL) to need a
dated update, and which parts still hold?

## Why a spike
The Director asked for an update reflecting recent trends across the same
six tools. Whether anything material changed cannot be inferred without
rechecking each tool's own current documentation; guessing would risk the
exact failure modes DA-2026-10-01-01 already named as falsification
criteria (false release dates, fabricated evidence).

## Constraints
Same as DA-2026-10-01-01: no paid calls, installation, upgrades, schedules,
or live six-tool certification. Scope fixed to the same six tools (Codex,
Claude Code, Cursor, Grok Build, GitHub Copilot, Google Antigravity); the
Director explicitly declined to add new tools or narrow to one topic when
asked.

## Candidates
A: re-fetch each tool's official changelog/docs and diff against the
case-0005 register; update only what is source-grounded. B: skip to a live
fixture re-run without re-checking documentation first. C: do nothing until
a future adoption decision forces it.

## Evaluation criteria
Per-tool: is there a dated, source-grounded change since 2026-10-01 that
touches a stage in the existing eight-stage matrix? Is any cited source URL
now redirected, moved, or unreachable? Does any change upgrade a cell from
no-grounds to Inferred, or merely refine wording?

## Research log
See `evidence/research.md` for the six (plus one retry) fetch dispatches,
their coverage gaps, and per-tool findings, each dated 2026-12-03.

## Comparison
A was selected. B was rejected: the existing guide already states live
status is Unknown until a fixture records it, and a fixture re-run without
first knowing what changed would re-test the same primitives case-0005
already covered while missing the two genuinely new items (Codex 0.171.0
agent-tree suspension/recovery; Claude Code's now-readable, previously
untested changelog). C was rejected because the Director asked for the
update now, and the cost of re-checking six official doc sets is small
compared to leaving the guide silently two months stale.

## Cost and quality judgment
No paid service invoked; all fetches were of public documentation pages.
One tool (Grok Build) could not be read at all for dated entries (403/404
on every official URL tried) and one (Cursor) has a six-week coverage gap
in what the fetch tool could read — both are recorded as open gaps, not
papered over with a confident-sounding negative.

## Selection
- Selected: A. Update the compatibility guide's assessment date, source
  register, and only the specific passages the research log grounds;
  leave every other passage and every live-status cell unchanged.
- Rationale: matches the existing guide's own evidentiary bar (Inferred
  from documentation, never Verified without a recorded fixture run) and
  avoids claiming more than six official-doc fetches actually support.
- Discard B: would re-test known-covered primitives while leaving the two
  real deltas unexamined.
- Discard C: the Director asked for this refresh now.

## Evidence
`evidence/research.md`.

## Next action (exactly one)
- [x] Implementation issue: LISS-0078 updates
  `docs/collaboration/native-subagent-loop-compatibility.md` (assessment
  date, Codex/Claude Code narrative, Grok Build source register domain
  change, source URLs) under WP-0028's Implementer phase. No template or
  guide structure changes; no new fixture is run by this case.

## Open risks after close
Grok Build's changelog remains unreadable by automated fetch; Cursor's
2026-11-07 through 2026-12-03 window is unread; several Codex and Claude
Code entries are summary-only, not verbatim. A later refresh should retry
these with a different access path (for example, an authenticated browser
session) before upgrading any cell past Inferred.
