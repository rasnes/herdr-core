# 0002: Two-person test and dogfooding environment

- Status: proposed
- Date: 2026-12-29
- Related: [0001: Shared team sessions](0001-shared-team-sessions.md)

## Context

ADR 0001 lists requirements for two or more people sharing a herdr-core. So
far they have been checked by hand with a Mac and a Linux machine. That is slow,
hard to repeat, and will not catch regressions when the forks pull in upstream
changes.

We want an environment where an agent can build, test and fix this behaviour
mostly on its own, and where people can judge how it feels.

Nothing below is decided or built. Facts were checked by reading this checkout
and the sibling `herdr-app` checkout. Nothing here has been run yet; untested
points say so.

## What exists today

**herdr-core tests** (`crates/herdr-core/tests/common/`):

- `Session`: an isolated core with its own home and state.
- `fake_ssh`: connects isolated cores as machines without a network. It can
  also simulate an unreachable machine.
- `Viewer`: attaches to a terminal, types, resizes and renders what it receives.

**herdr-app sandbox** (`scripts/sandbox`, Linux only): a throwaway app with its
own core state, app settings and hidden display. It is a developer script, not a
security boundary: programs in it run as your user.

It is only partly isolated. By default it still uses your real home folder and
`~/.config/herdr-core/config.toml`. If that config sets `socket`, or `HC_SOCKET`
is set, the sandbox would connect to the real core, and `sandbox down` would
stop it. This follows from the code; it was not tried.

- Act: `do <command>`, `click`, `drag`, `type`, `key`.
- Observe: `ls`, `status`, `shot`, `log`, and `hc` against the sandbox core.
- `HERDR_APP_SANDBOX=<name>` runs several side by side, each with its own core.

**Missing:**

- two sandboxes connected to one shared core
- a deterministic program that behaves like an agent
- pane scroll position in `status` (mods can read it through `panes()`)
- finding a button by name: clicks use window coordinates
- waiting for a condition: scripts have to poll
- mouse wheel as a documented input. `click x y 4` sends X button 4, which
  normally means wheel up; untested.

## Proposal

### Two people first

Start with two simulated people. That covers width, scroll, mod panes,
simultaneous typing and layout conflicts. Joining late is tested by connecting
the second person later. Add a third only when a scenario needs one.

### Three layers

| Layer | Covers | Where | Speed |
|---|---|---|---|
| Core tests | size, reconnect, history, simultaneous typing | herdr-core fork, normal test suite | seconds |
| App tests | layout and view logic inside one app | herdr-app fork, existing GPUI tests | seconds |
| Two-person scenarios | what each person sees and can do | herdr-app fork, on the sandbox | slow; 10-15 at most |

Put each check in the fastest layer that can catch the problem.

### The two-person sandbox

```text
Anna's app   -> Anna's core   --\
                                 >-- shared core -- fake agent, test repo
Rasmus's app -> Rasmus's core --/
```

- Three isolated cores: one per person and one shared, which plays the EC2
  server.
- The shared core is added to each person's core as a machine. `HC_SSH`, the
  hook core's own tests use, replaces real SSH.
- **Full isolation**, which the sandbox does not give today. Each core and app
  gets its own `HOME`, XDG folders and session name under `/var/tmp`, and
  `HC_SOCKET` is unset. Before doing anything, the setup checks that every core
  it talks to is its own, and refuses to run otherwise.
- **The shared core has its own start and cleanup.** `sandbox down` only handles
  one person's core. `HC_SSH` must be set before a person's core first starts,
  since `sandbox restart` leaves the core running.
- The app is built once, before both windows start.
- Cleanup also runs when a test fails or is interrupted, after saving
  screenshots and logs.
- App and core versions are recorded with each run.

### The fake agent

A small scripted program, free and repeatable. The first version does only what
the first two scenarios need: print numbered lines, draw an input field, and
redraw on resize. It has two modes, matching real agents: full screen with mouse
capture, and normal scrollback. Echoing typing, permission prompts and status
reports (OSC 7501) are added when a scenario needs them.

It is a stand-in. Occasional runs with real Claude Code and Pi check that it
still behaves like them. Those cost money and need approval each time.

### Scenarios

Each scenario acts as one person, then checks both:

```sh
# illustration; these helpers do not exist
anna   open-files
expect rasmus terminal-width unchanged

anna   wheel up 20
expect anna   scrolled-up
expect rasmus at-bottom
```

Rules for reliable tests:

- Check facts (width, scroll position, open panes, text), not pixels.
  Screenshots are saved to explain failures.
- Wait for a condition with a time limit, never for a fixed time. To check that
  something did *not* change, first wait for proof that the action took effect.
- Compare before and after ("the width did not change") instead of expecting an
  exact number, which depends on fonts and layout.
- Every scenario starts from a clean state.
- Use Herdr commands for setup, and real input where the input is what is being
  tested. `terminal.scroll`, for example, scrolls Herdr's own view and would
  miss the shared-scroll problem.

### Requirements as tests

"Today" is what ADR 0001's hand tests or the code suggest. The first run
replaces it with a measured result.

| Requirement (ADR 0001) | Scenario | Layer | Today |
|---|---|---|---|
| Independent scroll | Anna scrolls; Rasmus's view stays | scenario | fails in full screen, passes in normal scrollback |
| Readable history | Rasmus joins late and reads earlier numbered lines, none missing or repeated | core + scenario | unknown |
| Pinned input | Anna scrolls up; the input field stays visible | scenario | fails |
| Pinned input | Anna types while scrolled up; her history does not jump | scenario | fails |
| Pinned input | a permission prompt appears while Anna is scrolled up; she can see and answer it | scenario | unknown |
| Free layout | Anna opens, resizes and closes Files; the shared width stays | scenario | fails |
| Private mod panes | Anna opens a mod pane; Rasmus's app does not show it | scenario | fails |
| Generic | the same scenarios pass with both real agents | dogfooding | unknown |
| Reliable reading by agents | Anna scrolls up; `hc read` still returns the newest line | core | fails in full screen; expected to pass in normal scrollback |
| Stable size (0x0 attach) | focus and typing never resize, also over a link and after a reconnect | core | passes on one core; link untested |
| Stable size | an explicit resize reaches both people; history has no missing or repeated lines | core + scenario | unknown; history damage seen by hand |
| Stable size | a new terminal starts at the agreed shared size | core + scenario | open in ADR 0001 |
| Stable size | a phone-sized client attaches and types; the shared size stays | core | fails |
| Reconnect | Anna's connection drops while she is scrolled up; afterwards size and history are intact and Rasmus noticed nothing | core + scenario | unknown |
| Typing together | both type; every character arrives once | core | unknown |
| Layout conflict | both split at once; both apps end with the same layout | scenario | unknown |

Tests describe outcomes, so they hold whichever solution ADR 0001 ends up with.
The narrow-pane behaviour gets its scenario once that question is settled. Text
selection, search, seen and pinned marks, and notifications wait until the first
scenarios work.

Known failures are marked as expected, so the suite stays usable. If one starts
passing, the suite says so and the mark is removed.

### Way of working

1. Write the scenario and see it fail for the right reason.
2. Fix the behaviour until it passes.
3. Use the sandbox freely as both people and look at the screenshots.
4. Turn every new bug into a test in the fastest layer that catches it.
5. Run the suite after each upstream merge.

The agent asks before running paid agents, changing anything outside the
sandbox, or pushing. People decide how things should look and feel.

### Where it runs

- **Ubuntu laptop first.** The sandbox is made for Linux desktops, and its
  display is hidden, so it does not disturb normal use. Claude Code runs there
  with both repositories checked out. The laptop must stay awake.
- **Container later**, on the Mac mini or in GitHub CI, once the scenarios are
  worth running on every change. Scripts must not assume anything about the
  laptop. Whether the sandbox works in a container is untested.

### Live dogfooding

Some things need people and real machines: scroll smoothness, typing delay, Mac
behaviour and whether pairing feels good. For that, the Mac and the laptop join
a separate test core over real SSH, using test builds with their own app home
and core session. An agent can take part as another person through a sandboxed
window.

On a Mac the agent can take screenshots and run Herdr commands, but does not
fake mouse or keyboard input, since that would use the real screen.

### Order of work

1. **Isolation:** make the sandbox fully separate from the real Herdr.
2. **Trial:** one sandboxed window on the laptop, one wheel scroll of a
   full-screen program, one screenshot. If wheel input does not work, solve that
   before going on.
3. Core tests for the 0x0 size over a machine link and after a reconnect.
4. The simple fake agent, the shared core and the two-person sandbox.
5. The first two scenarios: Files and width, and scroll in both modes.
6. The remaining scenarios, giving a measured baseline.
7. The changes from ADR 0001, one at a time, each against its tests.
8. Container and CI.

## Consequences

- Requirements become checkable, and upstream merges get a safety net.
- The forks carry more code. Keep it in new files where possible and offer the
  generally useful parts, such as the two-person sandbox, upstream.
- Window tests are slower and more fragile than core tests, so the number is
  kept small.
- A green suite does not prove that it works well on a Mac, over a slow network,
  or with every real agent version.

## Alternatives

- **Testing by hand only:** finds problems of feel, but does not catch
  regressions.
- **Core tests only:** fast, but cannot see scroll, panels or mod panes.
- **Container first:** more repeatable, but adds an untested layer before we
  know the sandbox does what we need.
- **Automating the real Mac desktop:** takes over someone's screen and risks
  touching their real sessions.
- **Comparing screenshots:** breaks on small font or theme changes.

## Open questions

- Does wheel input reach a full-screen program through the sandbox? The app's
  code treats mouse button 4 as wheel up, so it should, unless the hidden
  display marks the event as emulated.
- How should tests read scroll position: a small test mod, or a new field in
  the app's `status`?
- Should clicks find elements by name, or are commands and a few fixed
  positions enough?
- What language should the scenarios use: shell like the sandbox, or Bun, which
  herdr-app already uses for script tests?
- How well does the fake agent need to copy Claude Code's redraw on resize,
  which is the likely cause of the damaged history?
- Which core and app versions are tested together, and who updates them?
