# 0001: Shared team sessions on herdr-core

- Status: proposed
- Date: 2026-12-29

## Context

A small team (5–8 people) wants to work in the same live agent sessions on a
shared Linux server (EC2) instead of everyone keeping a private session on
their own laptop. A colleague can open a running session, read the whole
conversation, and type into it.

Each person runs the Herdr app and a local herdr-core on a Mac; the shared
EC2 core is added as a machine. The team uses Claude Code; the solution should
be generic, so other terminal agents such as Pi work too, given the right
settings. Core stays agent-neutral (no agent names, no prompt parsing).
Private work stays on each person's Mac core. One worktree is one workspace,
and we accept one writing agent per worktree for now.

Nothing below is decided. It records requirements, findings and proposals.

This fork is for exploration. The code here should stay minimal: we prefer to
maintain setup, customization and UI in mods (per person) and leave core to
upstream. Facts below were checked by reading this checkout and the sibling
`herdr-app` checkout, and by two-client smoke tests against one core. Points
that are inferred or untested say so.

## Proposal

### The rule

Terminals and files are shared, but how you view them is private.

| Shared | Private |
|---|---|
| files and git worktrees | which panels and mod panes you have open |
| terminals and agents | their size and position |
| data mods save on the shared machine | scroll position, focus and zoom |

Files have one real copy on the shared machine; there are no per-person copies.

Exception: seen and pinned marks on agents are shared today (stored as terminal
labels), so one person looking at a finished agent marks it seen for everyone.
Whether that should become private is open.

### Requirements

1. **Independent scroll**: scrolling never moves anyone else's view.
2. **Readable history**: someone who joins late can read the conversation.
3. **Pinned input**: the agent's text entry field stays visible while you
   scroll up.
4. **Free layout**: Files, Changes and any other panel can be any size, and
   that never changes what others see.
5. **Private mod panes**: a mod opened by one person does not open for others.
   Any mod should work without being forked or patched.
6. **Generic**: no agent-specific code in the app or core.
7. **Reliable reading by agents**: an agent reading a terminal with `hc read`
   gets its latest output, whether or not someone has scrolled or is using it.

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
- mod panes placed in a tab: today they are part of the shared layout tree, so
  they open for everyone, with an error where the mod is not installed
- terminal processes: PTY, screen, scrollback and program state, including
  the one PTY grid size (cols×rows) a terminal runs with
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
- the Files and Changes panels: they belong to the personal app layout

### Collaboration model: shared terminal, not co-editing

A shared terminal is a shared screen and keyboard (the tmux/Zellij model):
every keystroke is forwarded immediately to the same PTY, so all attached
teammates see it live, modulo the program's own echo/redraw and network
latency. There is no per-person input buffer and no identity on screen.

- Simultaneous typing from two people merges in the program's input stream
  (interleaved characters, shared Backspace/Enter). Treat it as turn-taking:
  don't type while someone else is typing. This is a convention, not a
  blocker; a presence indicator can help later.
- Scroll, input and width are covered in the next three sections.
- Structural edits (new/close/rename/move tab, split, pane resize) are
  shared. Closing a tab/pane ends its terminals for everyone. Concurrent
  structural edits are CAS, not merged: one screen gets "Layout changed
  elsewhere" and adopts the other layout.

### Scroll, history and pinned input

Cause: full-screen agents use the alternate screen and capture the mouse, so
the app sends wheel movement to the shared program. Both agents have a mode
that uses normal scrollback, which the app already scrolls per viewer:

| Agent | Setting on the shared server |
|---|---|
| Claude Code | `"tui": "default"` in `~/.claude/settings.json` |
| Pi | `"tuiMode": "regular"` (its default is `"fullscreen"`) |

Proposal: use these modes. Tested with Claude Code: scroll became mostly
independent. Not yet tested with Pi. On attach the app asks for up to 2,000
lines of history, so very long sessions may not be fully covered.

Cost: the input field is part of the output in these modes and scrolls away.
Proposal: while scrolled up, the app splits the view, with local history on
top and the live bottom rows below. This needs an app change but no knowledge
of the agent. How many rows to pin is open.

The earlier idea of recording full-screen output locally is dropped: it starts
at attach, so late joiners get nothing, and the program only draws visible
rows, so the recording would have gaps.

### Agents reading a terminal

Scrolling a full-screen agent also changes what other agents can read. Seen on
2026-12-29: Claude Code ran `hc read --lines` on a Pi session that was scrolled
up a little, and the end of Pi's answer was missing.

Cause: a full-screen program only gives core the screen it currently draws. For
history, core scrolls the real program and then scrolls it back. If someone has
already scrolled up, core cannot know where to return to, so it leaves the view
alone and returns the visible part. This is deliberate and tested
(`a_view_someone_scrolled_up_is_left_alone`), but for a shared session it works
like a bug:

- `hc read --lines` warns that "older output may be missing", when here the
  newest output was missing.
- `hc read` without history gave the same scrolled view with no warning.
- Upstream issue
  [#130](https://github.com/herdrdev/herdr-core/issues/130) reports the opposite
  side: reading history disturbs a person who is scrolling or typing.

Proposal: normal-scrollback mode should solve this as well, since core then
keeps the history itself and each app scrolls its own copy. Not yet tested. For
programs that only have a full-screen mode, ask upstream for at least a correct
warning that the view is scrolled and newer output may be missing.

### Stable terminal width

A program has one grid size. Today a viewer that types, clicks or focuses
applies its own pane size, and the viewer in control also applies its layout
changes. In the smoke test, opening Files on the Mac shrank the terminal to
about 45 columns for everyone. In normal-scrollback mode history was also
damaged: duplicated and missing lines, probably from redraws on resize. So
normal-scrollback mode depends on a stable width.

Proposal: the shared size changes only by an explicit action.

- Having every app store the same shared size in core does not work. Tested
  against core: a viewer that types before it learns of a resize reverts it,
  and apps that echo each size they receive can flip between two sizes without
  settling.
- Attaching with size 0x0 works on one core: core reads it as no preference,
  so focus and typing never resize. An explicit resize through a short second
  attach held for everyone. Not tested over a machine link.
- This only holds if everyone runs the changed app. A stock app or `hc attach`
  can still resize the terminal.

The smallest attached pane cannot set the shared size, since one person's panel
would then shrink everyone's terminal. See "Narrow panes and phones" for what a
narrower pane shows.

#### Clients we don't control

Seen on 2026-12-31: opening a terminal on the Mac mini core with the Heeler app
on an iPhone reformats it to the phone's width on the laptops too. herdr-app
0.1.15 lets a laptop take the size back when you click or return to the
terminal, but the program has then already been redrawn at phone width.

This is widely reported upstream, with no maintainer answer found in these
issues as of 2026-12-31:

- [herdr-app#1852](https://github.com/herdrdev/herdr-app/issues/1852) asks for a
  watch-only screen or a pinned size; a comment asks to keep the size while
  still typing. This is our requirement.
- [herdr-app#1974](https://github.com/herdrdev/herdr-app/issues/1974): opening a
  tab on the phone shrinks the desktop before any input.
- [herdr-app#1582](https://github.com/herdrdev/herdr-app/issues/1582): only
  hovering can take the size.
  [herdr-app#905](https://github.com/herdrdev/herdr-app/issues/905): hidden tabs
  can too.
- [herdr-core#266](https://github.com/herdrdev/herdr-core/issues/266) discusses
  typing from a phone without resizing.

Changing only our app (0x0) cannot stop Heeler, a stock app or `hc attach` from
resizing the terminal. That needs a rule in core.

Proposal: support #1852 upstream with a **pinned size per terminal**. While it is
set, attaching, focusing, typing and resizing a window never change the size;
only an explicit command does. Terminals without it behave as today. If accepted,
it replaces the 0x0 approach. Until then, the fallback for our own app is 0x0, or
watching as an observer and typing through `terminal.send`/`terminal.keys`, as
suggested in #266. The maintainer recommends observers for viewers that nobody
types into; whether that route covers all keyboard and mouse input is unknown.

### Narrow panes and phones

A phone is just a very narrow pane. When a pane is smaller than the shared
terminal, in width or height, the proposal is:

- **Crop and pan** the live terminal: text keeps its size, you move sideways, and
  the view follows the cursor while you type.
- **An optional reading view** that wraps the local scrollback to any width. It
  needs no agent transcript, so it stays generic.

The reading view only works in normal-scrollback mode and only covers the history
the app has. Lines the agent already broke at the shared width may look ragged.

A pinned size alone is not enough for phones: someone who tried a similar policy
in #266 kept the desktop width but could not reach the right-hand columns on the
phone. Heeler and Herdr Mobile would have to add panning themselves
([herdr-app#2173](https://github.com/herdrdev/herdr-app/issues/2173)).

Rejected: scaling (unreadable in a narrow pane) and rewrapping the live screen
(breaks programs that draw at fixed positions).

### Private mod panes

Mods open panes through app commands (`pane.split`, `tab.new`), and the app
stores them in the shared layout document. Each app already keeps a separate
private view (focus, zoom, selected tab).

Proposal: on shared machines the app keeps mod panes in that private view, by
default, with an explicit way to share one. Mods should then work unchanged.
To work out: remembering placement when a neighbouring terminal closes or
moves, keeping private sizes out of the shared split sizes, and tabs that hold
only a mod. Terminal splits stay shared in v1.

### Later option: one input line per person

Each person could write on their own line beside the terminal, visible to
everyone as they type, and Enter would send the whole line. That avoids mixed
letters and shows who is writing. The agent itself has only one input field, so
the lines would live in Herdr.

Not for v1. The agent's `/` menus, file suggestions and permission prompts would
not work there, drafts need live syncing, and it overlaps with the pinned input.

### Known limits

- Programs with only a full-screen mode, such as `vim`, still scroll together.
- History is bounded: core keeps 5 MB per terminal by default, the app asks for
  2,000 lines on attach and keeps at most 10,000 lines or 10 MB.
- An explicit resize can still damage history, because agents redraw their
  conversation at the new width.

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
- Two people with the same file open each have their own unsaved changes. For
  v1 the convention is not to edit the same file at the same time.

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

### Where the work goes

One core change is proposed, and only upstream: a pinned size per terminal
(#1852). We would also report the misleading `hc read` warning. We do not plan to
carry core changes in our fork.

The app would need three changes, all following the rule above:

1. a stable terminal width that local panels don't affect
2. a pinned input area while scrolled up
3. private mod panes

That is a real fork to maintain. Ask the Herdr maintainer early whether a
"shared machine" mode would be accepted upstream. The rest is deployment (EC2
core, machine add, worktrees, agent settings, git identity) and conventions.

**Postponed from v1:** seeing who sent what in a shared session. The
handover listed it as a requirement, but v1 deliberately leaves it out (no
attribution/presence in the terminal); state this openly when the trial is
reviewed.

The only other candidate core change is generic authorship/presence, if the team
later wants a "who is typing / who typed when" mod. Proposal: run the trial
without this patch. If it is built later:

- `last_input: {core: {id, name}, at_ms}` on the `Terminal` record (same
  `CoreInfo` shape as hello; the nearest core, own `core.info` for local
  viewers), plus a throttled `input` event when the actor changes or after an
  idle gap.
- Viewer keyboard input only: no automatic replies, no observe viewers, no
  `hc send` keys, and **no mouse input** — scrolling in a TUI such as Claude
  Code can send wheel bytes, which must not read as someone typing. Name is a
  machine label, not identity/security.
- Intended to be a small upstream-friendly patch; not required for v1.

Everything else (private/public `+` dropdown, presence badges, editor UX)
belongs in mods.

### Trial and finish line

- **Smoke tests so far**: live typing works; tab selection and normal
  scrollback are independent. Full-screen scroll and width are shared, and mod
  panes open on both machines.
- **Before the trial**: agree on this proposal and the open questions, then
  re-test scroll, history, width, mod panes, layout conflicts, seen/pins and
  notifications with two clients, including over a machine link.
- **Finish line**: two people, one real feature, two weeks; then decide from
  observed friction whether to continue, adjust, or stop.

## Consequences

- Core stays upstream, including the proposed pinned size. The app fork carries
  the three changes above, and everyone on the team has to run it.
- Normal-scrollback mode may flicker and use more memory in long sessions.
- Shared sessions behave as a live shared terminal (tmux/Zellij-style) for
  input and program state: good for reading, reviewing and taking turns;
  simultaneous typing remains a social/UX cost, not data corruption.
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
- Mod-only transcript polling as the scroll answer: an extra approximate pane,
  not true per-viewer scrollback.
- Patching each mod to open privately: rejected, since free choice of mods is
  the point.

## Open questions

- Will upstream accept a pinned size in core, and if not, is a fallback that
  phones can still break good enough?
- Should seen and pinned marks become private?
- What sets the initial shared size, and who may change it?
- How is a mod pane shared on purpose?
- Where does the person → git name/email roster live (server config vs Mac
  git config passed at terminal creation)?
- How is the shared EC2 machine presented in the UI (later `+` dropdown vs
  per-machine `+` as today)? Deferred; details to be figured out.
- How much notification noise (every app alerted for every shared agent) is
  tolerable, and whether a mod-level mute/seen tweak is worth it after the
  smoke test.
