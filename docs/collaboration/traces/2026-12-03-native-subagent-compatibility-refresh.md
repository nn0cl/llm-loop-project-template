# Native subagent compatibility refresh: implementation trace

## Request and authority

- Date: 2026-12-03.
- Active persona: Planner for LISS-0077/case-0006; Implementer for LISS-0078.
- Covering design agreement: DA-2026-12-03-01 (item-0024, WP-0028). Does
  not reopen DA-2026-10-01-01 or WP-0027.
- Operating path: Architecture Path, docs-only.
- Planning size: M (per audit.require_traces_for_m_plus, this trace is
  required).

## What prompted this

The Director asked, in chat, to update the project reflecting recent
AI-solution trends, directing the work at the already-checked-out
`codex/native-subagent-loop-support` branch. Because WP-0027 (the prior
native-subagent compatibility work) was already Director-closed, this
could not be executed as a continuation of that closed plan; a new,
narrower backlog item/agreement/work plan was created instead. The scope
question ("re-check the existing six tools only" vs. "also scan for new
tools" vs. "focus on one named tool/feature") was put to the Director via
an explicit choice; the Director chose the first option.

## Research performed

Six parallel `web-fetch` subagent dispatches (plus one retry after a
blocked URL), each given a fixed primary-source URL and a closed list of
topics, instructed not to guess and to report HTTP status and exact page
text. Full per-tool findings, verbatim/summary markers, and explicit
coverage gaps are recorded in
`docs/spike/case-0006-native-subagent-compatibility-refresh/evidence/research.md`.
One supplementary `WebSearch` call (standard mode, six queries) ran first,
to scope which changelog pages were worth fetching directly; its output is
not cited as a grounding source anywhere in the guide update — only the
subsequent direct page reads are.

## Changes made

`docs/collaboration/native-subagent-loop-compatibility.md`:
- Added a "Refresh log" section recording the 2026-12-03 pass and its
  scope/limits.
- Updated the Status-and-scope paragraph to state Codex's changelog now
  runs through CLI 0.173.0 and that Claude Code's changelog, unreadable at
  the 2026-10-01 baseline, is now a large documented (Inferred, not
  Verified) surface.
- Updated the Stage 7 matrix row for Codex, Claude Code, and Google
  Antigravity to cite three new source keys (C9, L5, T5) for newly
  documented, still-untested primitives, without changing any cell's
  live-status wording (all remain Unknown until a fixture runs).
- Updated the Codex, Claude Code, Grok Build, and Google Antigravity
  per-tool prose subsections with the corresponding dated findings.
- Added C9/L5/T5 to the official source register with their retrieval
  date and what each was read for; noted the `docs.x.ai` -> `docs.grok.com`
  redirect and the still-unreadable Grok Build changelog.

No template, no agent-tool-conformance file, and no other collaboration
contract file changed. No live-status cell was changed; no new fixture was
run; no claim of Verified status was added anywhere.

## Verification

```text
$ python3 scripts/check-contract-consistency.py --repo .
contract consistency: all checks passed

$ git diff --check
(no output — no whitespace/conflict-marker issues)
```

Source-URL spot-check: the three fetching subagents whose transcripts this
trace relies on reported HTTP 200 for `code.claude.com/docs/en/changelog`,
`learn.chatgpt.com/docs/changelog` (redirect target, 308 from
`developers.openai.com/codex/changelog`), and `antigravity.google/docs/changelog`;
and reported the `docs.x.ai` -> `docs.grok.com` 301 redirect together with
a 403 on `x.ai/changelog/build` and a 404 on `docs.grok.com/build/changelog`.
No URL added to the guide's source register was cited without a
corresponding direct-fetch report confirming its content.

## Self-review (short form, per docs/templates/self-review.md)

Escalating to the risks actually searched for, since this changes a
contract file read by every future session (planning size M warrants more
than the bare short form, but the change itself is additive prose plus
three new source citations, not a structural rewrite):

- **Risk: a cited date or version is wrong.** Checked by requiring every
  new claim in the guide to trace to a `[V]` (verbatim) or explicitly
  flagged `[S]` (summary-only) line in `evidence/research.md`; the one
  `[S]`-only claim used in the guide text itself (SubagentStop fix) is
  phrased as a fix description, matching its `[S]` flag, not stated as a
  verbatim quote.
- **Risk: an unread coverage gap is presented as a confirmed absence of
  change.** Checked by writing the gap explicitly into both the research
  log and the guide's Refresh log (Grok Build changelog unreadable;
  Cursor's 2026-11-07–2026-12-03 window unread) instead of omitting it.
- **Risk: a documentation delta is mistaken for a live/Verified result.**
  Checked by never touching the live-status wording of any matrix cell and
  by stating "untested" next to every new C9/L5/T5 citation in the matrix
  itself.
- **Risk: this refresh is mistaken for reopening WP-0027.** Checked by
  creating a new item/agreement/work-plan/issue set (item-0024,
  DA-2026-12-03-01, WP-0028, LISS-0077/0078) rather than editing the closed
  WP-0027 or DA-2026-10-01-01 records.
- **Risk: a redirected source URL is cited as if still at its old
  location.** Checked by recording the `docs.x.ai` -> `docs.grok.com`
  redirect explicitly rather than silently updating G1–G5 to the new
  domain or leaving them to look unchanged.

Result: `python3 scripts/check-contract-consistency.py --repo .` ->
`contract consistency: all checks passed`; `git diff --check` -> no output.

## Next action

Record Preflight in WP-0028, then dispatch a fresh, separate-context
Reviewer with only the allowlisted artifacts (agreement, issues, backlog
item, work plan, the diff, case-0006 and its evidence file) — not this
trace's reasoning, and not this session's chat history.
