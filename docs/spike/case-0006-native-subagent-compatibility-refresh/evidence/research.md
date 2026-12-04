# Research log: native subagent compatibility refresh (2026-12-03)

Retrieved 2026-12-03 (Asia/Tokyo) via six parallel `web-fetch` subagent
dispatches plus one retry, each given a fixed URL and topic list and
instructed not to guess. `[V]` below marks text the fetching agent read
verbatim on the page; `[S]` marks text that came only from the fetch tool's
own model-extracted summary of an unread stretch (lower confidence, kept
because the agent flagged it explicitly rather than silently dropping it).
Dates are the labels as printed on each page. This log supersedes nothing
in `evidence/research.md` under case-0005; it is a dated continuation,
consistent with that file's own practice of recording retrieval date per
tool.

## Coverage gaps (read before trusting an absence)

- Codex: `developers.openai.com/codex/changelog` redirects (308) to
  `learn.chatgpt.com/docs/changelog`. The fetch covered 2026-11-13 through
  2026-12-02 verbatim/summary; content for 2026-10-01 through 2026-11-12
  did not load (the page truncated before reaching an "October 2026"
  section visible only in navigation). Treat anything about that six-week
  window as unknown, not absent.
- Claude Code: `code.claude.com/docs/en/changelog` is a 1.5M-character page;
  the fetch read the newest ~120K characters, reaching 2.1.326 (2026-11-16).
  Entries from 2.1.325 back to 2026-10-01 were not read. Treat that window
  as unknown.
- Cursor: `cursor.com/changelog` (page 1) and `/page/2` were read in full,
  covering 2026-08-27 through 2026-11-06. **No entry dated 2026-11-07
  through 2026-12-03 was found in the fetched pages** — the newest entry on
  page 1 is 2026-11-06, so later entries either do not exist yet in the
  indexed changelog or sit on a page not fetched. Recheck before relying on
  "no change" for Cursor in that window.
- Grok Build: `x.ai/changelog/build` returned HTTP 403 on two separate
  attempts (different agents, same result) — a permanent failure, not a
  transient one. `docs.x.ai/build/changelog` 301-redirects to
  `docs.grok.com/build/changelog`, which returns HTTP 404. No dated
  changelog entry could be read from any official URL. The only version
  numbers below (v1.0.70, v1.0.92) come from a prior `WebSearch` call
  against third-party/cached snippets, not a direct page read — treat them
  as unconfirmed leads, not grounds.
- GitHub Copilot: the changelog label page was read verbatim for titles
  only (2026-08-28 through 2026-12-02); entry bodies were not opened, so a
  title that looks unrelated could still cover a flagged topic in its body.
- Google Antigravity: `antigravity.google/docs/changelog` was read for App
  entries 2026-10-07 through 2026-11-30 and CLI entries 2026-10-14 through
  2026-11-24. CLI entries before 2026-10-14 and after 2026-11-24, and App
  entries between 2026-09-30 and 2026-10-07, were not read.

## Codex (official source: learn.chatgpt.com/docs/changelog, redirected from developers.openai.com/codex/changelog)

Installed-version baseline in case-0005 was CLI 0.153.4 (2026-10-01). The
changelog now runs through **CLI 0.173.0, dated 2026-12-02** — roughly
twenty releases in two months; re-verify the installed version before any
local probe, per the existing guide's own caution.

- **0.173.0 (2026-12-02)** [V]: PR #62831 "Let required hooks block
  continuation on failure" — `onFailure: "block"` on a synchronous
  command/MCP-tool hook now stops a `PreToolUse` check's tool from running.
  PR #62567 adds OpenTelemetry for subagent lifecycles. PR #62609 applies
  backpressure to app-server request replay on thread resume.
- **0.172.0 (2026-11-24)** [V]: `codex exec resume` restores saved sandbox
  permissions, working directory and workspace roots unless overridden.
  Interrupting a parent turn now preserves queued replies from child agents
  for the next turn. PR #62437 defers Git worktree status until the turn
  starts.
- **0.171.0 (2026-11-20)** [V/S]: [V] PR #61198 "Add graceful agent-tree
  suspension and recovery" — the first source-grounded Codex primitive
  naming suspension/recovery of a whole agent tree, directly on-topic for
  Stage 7 (continuation/recovery), though still Inferred, not Verified,
  until exercised. [V] TUI workspace enabled by default, with subagent
  transcripts shown alongside the main conversation. [V] Drafts, queued
  follow-ups and interrupted input are preserved with their original
  threads across session switch/resume. [V] GPT-6.2 Sol/Astra added to
  model catalogs, Sol as default. [S, unverified] Other PR titles mention
  subagent attribution, item-boundary interrupts for subagents, worktree
  metadata, root session ID for forks, and waking idle recipients — these
  came only from the tool's own summary of an unread stretch.
- **0.169.0 / 0.168.0 (2026-11-13)** [V]: agent follow-ups now reach the
  running turn through native turn-input delivery (PR #58829); host-owned
  turn admission added to the agent runtime (PR #58963); a feature-gated
  account check gates CLI thread resume (PR #58890); hosted child threads
  can inherit a root session ID (PR #59000); environment hook decisions can
  be delivered while output reads are queued (PR #58996).

No entry read verbatim establishes idle-parent or closed-client wake; 0.171.0's
agent-tree suspension/recovery is the closest new candidate and should be the
next thing a disposable fixture actually tests, not assumed to resolve Stage 7.

## Claude Code (official source: code.claude.com/docs/en/changelog)

Case-0005's baseline recorded Claude Code as **absent from PATH** — no local
version was ever exercised. The changelog itself is now readable and dense
(versions 2.1.326 through 2.1.335, 2026-11-16 through 2026-12-03), which is
itself the main finding: Claude Code has a large *Inferred* surface that was
previously entirely untested, not merely "a comparison target."

- **2.1.335 (2026-12-03)** [V]: added an `Interrupt` hook event, firing on
  turn interruption, that reports whether a person, another session, or the
  system stopped it. Fixed starting several `isolation:worktree` agents at
  once sometimes failing with "failed to read commondir". Fixed a
  background agent losing its task when woken in a session that saves no
  transcript.
- **2.1.334 (2026-12-01) / 2.1.333 (2026-11-30)** [V]: fixed worktrees
  starting from the wrong branch/HEAD after moving into another repository;
  fixed resuming an unchanged worktree dropping an unpushed commit; fixed
  `--continue` not restoring permission mode and worktree state; added
  `agentId`/`tool_use_id` on hook events so a hook can identify which
  subagent or tool call triggered it; changed SDK sessions to end
  background commands/monitors once "the host is gone and no subagent
  runs" (directly relevant to closed-client continuation, in the negative:
  it describes an end condition, not a guaranteed wake); fixed idle
  background sessions woken by a finished task "never being retired,"
  i.e. a prior leak, not a new guarantee.
- **2.1.331 (2026-11-23)** [S, partly V]: [S] "SubagentStop hooks now wait
  for [the last reply] too" (fix to a prior miss, not a new feature). [V]
  `PermissionDenied` hook's `retry: true` tells Claude to retry a refused
  call "only if you asked for that call."
- **2.1.330/329/328 (2026-11-19–20)** [S]: `ExitWorktree`/the worktree-exit
  dialog no longer deletes a worktree another running session is using;
  environment variables from a `SessionStart` hook no longer lost on
  `claude -p --continue`; `Stop`/`SubagentStop` hooks now list a Monitor's
  script as `monitor` in `background_tasks`.

Agent teams (L2 in the existing guide, called "optional and not this
baseline") now have substantially more lifecycle plumbing in this window —
`TaskCompleted` hooks, teammate inbox messaging, approval-wait display — but
remain, by the existing guide's own framing, outside the portable baseline
until a later agreement says otherwise.

## Cursor (official source: cursor.com/changelog)

No entry dated 2026-10-01 through 2026-11-06 (the latest found) mentions
`.cursor/agents`, async/background subagents, `subagentStop`,
`followup_message`, or worktree isolation. The nearest topical entry,
"Agent SDK" (2026-10-20) [V], covers SDK bot session resume ("Follow-ups on
a pull request or Slack thread resume the same session"), not the CLI
subagent/task resume the existing guide's U-series sources describe. Given
the coverage gap noted above (nothing indexed past 2026-11-06), this is
**not evidence that Cursor shipped nothing** in the window — only that
nothing shipped in the six weeks this fetch could actually read.

## Grok Build (official source: was docs.x.ai, now redirects to docs.grok.com)

The one fact confirmed by a direct, verbatim page read: **`docs.x.ai/build/*`
now 301-redirects to `docs.grok.com/build/*`** (confirmed for `/build/overview`
and `/build/features/subagents`, both HTTP 200 after the redirect). This is
a source-register change the compatibility guide must carry, independent of
any feature claim. The redirected subagents page [V] now states: "Subagents
are independent child sessions with their own context. They return a summary
to the parent when finished. Enabled by default when the setting is unset,"
and names three built-in subagent types — `general-purpose`, `explore`
(read-only), `plan` (no shell, no edits) — none of which appeared in the
case-0005 research. The changelog itself (`x.ai/changelog/build`) returned
HTTP 403 on every attempt (two agents, three total tries across two URLs);
`docs.grok.com/build/changelog` returned HTTP 404. No dated entry was read
from any official source. Unconfirmed `WebSearch`-snippet leads only (not
page reads): v1.0.70 (~2026-10-23, web search usable from subagents) and
v1.0.92 (~2026-11-19, MCP image handling in headless/JSON output) — do not
cite these as grounds without an independent page read.

## GitHub Copilot (official source: github.blog/changelog, label=copilot; docs.github.com hooks-reference and fleet-mode pages)

No changelog title in range (2026-10-01 through 2026-12-02, read verbatim
for titles) names custom agents, fleet mode, Stop/subagent hooks, or
`/fork` vs `/new worktree`; entry bodies were not opened, so this is a
title-only negative, not a body-confirmed one. The hooks-reference and
fleet-mode docs (undated, current-state pages, not changelog) now state
verbatim: agent-scoped `Stop` hooks ignore further blocks "after eight
consecutive scoped blocks" (matches the existing guide's H2 claim exactly);
`subagentStart` fires "before [a subagent] runs" and `subagentStop` "can
block and force continuation" — a more specific grounding of H2 than the
case-0005 text had. The fleet-mode page separately cites an unlabeled
"runtime 1.0.52 changelog" stating `preToolUse`/`postToolUse`/
`subagentStart`/`subagentStop` "fire correctly for sub-agent tool calls,"
and that a start hook can prepend `additionalContext` to a child's first
prompt while a stop hook can request another child turn or replace the
parent-visible response — new detail, no date attached.

## Google Antigravity (official source: antigravity.google/docs/changelog)

Richest confirmed delta of the six. Relevant to the existing guide's T2/T3:

- **CLI v1.5.6 (2026-11-11)** [S]: headline "Stop hook continuation" —
  "Added a `continuation_active` field to the JSON input of Stop hooks."
  This is new, more specific grounding for T3; it still does not establish
  wake-after-client-exit, only a field a hook can read mid-session.
- **App v2.29.0 (2026-11-03)** [V] and **App v2.35.0 (2026-11-23)** [V]:
  single-repo projects combine branch and Git-worktree selection into one
  menu; fixed Git worktrees created for subagents not carrying over
  uncommitted local changes — both relevant to T2 (verify base/branch
  selection) and worth re-checking against the existing guide's instruction
  to "verify the base/branch and Git project worktree selection."
- **App v2.33.0 (2026-11-17)** [V]: "Git worktrees, agents and terminals
  now run on the host for SSH connections" — a new remote-execution surface
  not covered by the existing guide, out of scope for this refresh (local
  setup only) but worth a backlog note.
- No entry in range states or implies a "share" workspace option distinct
  from the existing `branch`/`inherit` pair the guide already documents.

## Net effect on the per-stage matrix

Only two cells have genuinely new primary-source grounds strong enough to
change guide text (not just the assessment date): Codex Stage 7 (0.171.0
agent-tree suspension/recovery — still Inferred, now with a named
mechanism instead of "none") and Claude Code generally (previously
untested on this machine; now a large Inferred surface across worktree
isolation, hooks, background/resume, matching L1/L3 at finer grain). Every
other cell's live status remains **Unknown** exactly as before — a
documentation delta is not a fixture run.
