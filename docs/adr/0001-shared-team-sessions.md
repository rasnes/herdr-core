# 0001: Shared team sessions on herdr-core

- Status: proposed
- Date: 2026-12-29

## Context

A small team (5–8 people) wants to work in the same live agent sessions on a
shared Linux server (EC2) instead of everyone keeping a private session on
their own laptop. A colleague can open a running session, read the whole
conversation, and type into it.

Each person runs the Herdr app and a local herdr-core on a Mac; the shared
EC2 core is added as a machine. Any CLI agent must work: the terminal stays
the shared thing, and core stays agent-neutral (no agent names, no prompt
parsing). Private work stays on each person's Mac core. One worktree is one
workspace; all its tabs are shared, and we accept one writing agent per
worktree for now.

This fork is for exploration. The code here should stay minimal: we prefer to
maintain setup, customization and UI in mods (per person) and leave core to
upstream. Facts below were checked by reading this checkout and the sibling
`herdr-app` checkout; nobody has run the two-Mac/one-EC2 setup yet. The first
step is a smoke test, not code (see Trial and finish line).

## Decision

### Topology

- **EC2**: one shared Unix user, one herdr-core session. Repos, worktrees,
  agents and templates live there. Git identity and push credentials are
  shared-account facts (see below).
- **Each Mac**: Herdr app + local core. Local ("This computer") spaces are
  private. The shared EC2 core is added as a machine; its spaces are public
  and shared by everyone connected to that core.
- **Onboarding**: `hc machine add` (or Settings → Machines / Add machine)
  per teammate, SSH access to the server, systemd lingering enabled so the
  core survives logout.
- **Credentials**: everyone who can reach the shared core has the server
  account's full access (that is the handover's accepted trust model). Keep
  that account's credentials mostly read-only; run apply/deploys from a
  laptop or CI, not from the server. Shared credentials are readable by all
  who have the account; identity here is attribution, not security.
- **Access back to Macs**: the server cannot reach a teammate's private Mac
  sessions in general. The exception is a Mac terminal that starts work on
  the server through `hc`: the server can then read and type into that Mac
  terminal. So start shared agents on the server, not from a private agent.

### What is shared and what is not

The core stores one layout document (`herdr-app`) per machine, synchronized
to every attached app via compare-and-swap (`doc.get`/`doc.set`).

Shared, for spaces on the EC2 core:

- spaces (name, folder, order), tabs, and each tab's layout tree (splits,
  pane sizes/options, terminal and mod block addresses)
- terminal processes: PTY, screen, scrollback and program state
- files and git worktree on the shared server
- agent seen and pin state: the app writes these as terminal labels
  (`herdr.seen`, `herdr.pinned`), so when one person looks at a finished
  agent it is marked seen for everyone, and pinning applies to everyone
- notifications: each app alerts for every agent in its spaces, so on shared
  spaces everyone gets pinged whenever any shared agent is blocked or done.
  Expected to be the first annoyance of the trial.

Private, per app window (local `View` state and app settings):

- active space, selected tab, focused/zoomed pane, recent list
- local terminal view state (scroll, selection, search), window size, fonts,
  theme, app layout, sidebar state, mod overlays

### Collaboration model: shared terminal, not co-editing

A shared terminal is a shared screen and keyboard (the tmux/Zellij model):
every keystroke is forwarded immediately to the same PTY, so all attached
teammates see it live, modulo the program's own echo/redraw and network
latency. There is no per-person input buffer and no identity on screen.

- Simultaneous typing from two people merges in the program's input stream
  (interleaved characters, shared Backspace/Enter). Treat it as turn-taking:
  don't type while someone else is typing. This is a convention, not a
  blocker; a presence indicator can help later.
- Whoever typed/focused/resized last becomes the terminal's size leader, so
  teammates with different window sizes/zoom can make the shared grid switch.
  Known ergonomics risk to watch.
- Scrolling is local only in normal scrollback. In a full-screen TUI (alt
  screen or mouse tracking, e.g. an agent CLI), scroll is sent as keys or
  mouse-wheel input to the shared program, so one person scrolling affects
  everyone.
- Structural edits (new/close/rename/move tab, split, pane resize) are
  shared. Closing a tab/pane ends its terminals for everyone. Concurrent
  structural edits are CAS, not merged: one screen gets "Layout changed
  elsewhere" and adopts the other layout.

### Editors and file review: mods, not shared terminals

Mods such as the Files/Changes panels (including the Power Tools editor) run
inside each person's Herdr app and talk to the shared machine through core
APIs (`file.read`/`file.write`/`file.edit`, `exec` for git). Each person gets
their own UI instance over the shared worktree: independent open file,
buffer, cursor, scroll, search and diff view.

- Reading, browsing and diffs are independent and safe.
- Edits are separate buffers saved to the shared filesystem: last save wins
  for whole-file writes (`file.write`); exact-snippet edits (`file.edit`)
  fail safely if the target text changed. Other people's/agents' changes do
  not appear in an open buffer unless reloaded. No live co-editing.
- A mod block placed in a shared tab is in the shared layout tree, so its
  presence/props are visible to all; its internal UI state stays local
  unless the mod itself stores it in shared storage.

A shared `ttt`/editor terminal remains an option for live screen-sharing
edits (single shared buffer/cursor), alongside per-person mod editors.

### Git identity

The trial's commit author is the **worktree owner** (one writer per
worktree): a deterministic simplification for v1. Colleagues who steer the
work in a shared session are not credited automatically; add them as
`Co-authored-by` (or credit them in the PR) when they materially contribute.
Do not derive commit authors from `last_input` (heuristic, easy to
misattribute).

Set the identity once when the worktree/agent is created. With several
worktrees Git refuses `--worktree` config until the repo enables it once:

```sh
git config extensions.worktreeConfig true   # once per repo
# then in each worktree:
git config --worktree user.name  "Anna Andersson"
git config --worktree user.email "anna@team.example"
```

(Or pass `GIT_AUTHOR_*`/`GIT_COMMITTER_*` via `hc run`'s `env` from a client
mod reading the Mac's git config.) Push uses one shared deploy key/bot
account under the shared Unix user; per-person identity is commit metadata
and PR credit, not credential isolation. Per-person credentials provide no
security under one Unix account.

### What, if anything, goes in core: v1 alpha

v1 alpha needs **no fork code**: it is a deployment recipe (EC2 core,
machine add, worktrees, agents/templates, git identity) plus per-person mods
and conventions above.

**Postponed from v1:** seeing who sent what in a shared session. The
handover listed it as a requirement, but v1 deliberately leaves it out (no
attribution/presence in the terminal); state this openly when the trial is
reviewed.

The only candidate core change is generic authorship/presence, if the team
later wants a "who is typing / who typed when" mod. **Decision: run the trial
without this patch.** If it is built later:

- `last_input: {core: {id, name}, at_ms}` on the `Terminal` record (same
  `CoreInfo` shape as hello; the nearest core, own `core.info` for local
  viewers), plus a throttled `input` event when the actor changes or after an
  idle gap.
- Viewer keyboard input only: no automatic replies, no observe viewers, no
  `hc send` keys, and **no mouse input** — scrolling in a TUI such as Claude
  Code can send wheel bytes, which must not read as someone typing. Name is a
  machine label, not identity/security.
- Intended to be a small upstream-friendly patch; not required for v1.

Everything else (private/public `+` dropdown, presence badges, editor UX,
layouts) belongs in personal copies of shipped mods or new mods.

### Trial and finish line

- **First step, before any code or mod work**: smoke-test two Macs attached to
  one EC2 core (shared spaces/tabs, layout sync and conflicts, terminal
  sharing, TUI scroll, size leader, seen/pins, notifications). Everything in
  this ADR is from reading code until that runs.
- **Finish line**: two people, one real feature, two weeks; then decide from
  observed friction whether to continue, adjust, or stop.

## Consequences

- Almost no maintained fork code: core stays upstream, each teammate
  customizes via mods and layouts.
- Shared sessions behave as a live shared terminal (tmux/Zellij-style):
  good for reading, reviewing and taking turns; simultaneous typing and
  shared scroll in TUIs are accepted social/UX costs, not data corruption.
- Multiple screens can keep independent focus, zoom, scrollback and mod UIs
  over one shared worktree and live processes.
- Structural layout edits, files, seen/pin labels and notifications are
  shared state with last-writer-wins/CAS semantics; no co-editing CRDT is
  introduced. Everyone being pinged for every blocked/done shared agent is
  the expected first annoyance.
- v1 has no "who sent what" attribution; the trial is judged without it.

## Alternatives

- Warp-style agent session sharing / hosted collaborative terminals
  (cloud-relayed links): works, but moves execution/session state off our
  self-hosted core and away from per-person mod customization; we prefer the
  modular local-app + shared-core model.
- Per-person Linux accounts and credentials on EC2: real isolation, but core
  is built around one account and this is out of scope for now.
- Upstreaming a hosted collaboration feature into core/app: rejected for v1;
  shared core + existing machine/layout sync already cover it, and core stays
  small.

## Open questions

- Where does the person → git name/email roster live (server config vs Mac
  git config passed at terminal creation)?
- How is the shared EC2 machine presented in the UI (later `+` dropdown vs
  per-machine `+` as today)? Deferred; details to be figured out.
- How much notification noise (every app alerted for every shared agent) is
  tolerable, and whether a mod-level mute/seen tweak is worth it after the
  smoke test.
