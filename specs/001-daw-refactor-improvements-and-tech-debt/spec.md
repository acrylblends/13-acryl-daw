# Feature Specification: Refactor, improvements and tech debt

**Feature Directory**: `specs/001-daw-refactor-improvements-and-tech-debt/`
**Status**: Active (standing ledger)
**Input**: The migration to the ACRYL frame (0.3.0), the owner's review of the studio's screens, and the debt found while building the registry entry.

## Objective

One canonical home for everything owed on ACRYLDAW: the leftovers of the agent-template era, the seams the engine and the page disagree on, and the interface decisions that make the studio slower to use than it should be. The ledger is cyclic: items are added as they are found, worked from `tasks.md`, and closed here. It does not end.

This round adds the first **UX review** of the studio as it stands (0.3.0), with a design artifact in `design/` proposing the next interface: what is displayed now, how it reads, and what it should be instead.

## Who benefits and why

- **Composers** get a studio where the first minute is not spent fighting the interface, and where the agent is a collaborator rather than a hidden panel.
- **The maintainer** gets one place to see what is broken, what is ugly and what is next, instead of rediscovering it in every session.
- **Agents** get a stable set of tools and a page whose state is legible, so they stop guessing.

## User stories

### User story 1 — the ledger is believable (P1)

A maintainer opens `tasks.md`, sees the debt with its evidence and its acceptance, and can pick the next item without asking anyone.

**Why this priority**: without this, every later milestone re-discovers the same problems.

**Independent test**: every open item names a file or a screen, a severity, and what "done" looks like; the closed ones say what proved them.

**Acceptance**

1. **Given** the ledger, **when** a new piece of debt is found, **then** it is appended with an id, a severity and an acceptance line in the same session.
2. **Given** a closed item, **then** its proof (a test name, a screenshot, a commit) is recorded next to it.

### User story 2 — the studio reads as a music tool (P1)

A composer who has never seen the app opens the home page and can start something musical without knowing what an engine is.

**Why this priority**: the current home page leads with a prompt box and a warning ("Nothing can write it: start ACE-Step…"), which is a dead end for a new person.

**Independent test**: a first-run session with no engine installed reaches a playable sketch in under two minutes, without reading documentation.

**Acceptance**

1. **Given** no engine is installed, **when** the app opens, **then** the first action offered is one that works (a template or a sketch), and the engine setup is a secondary, explained choice.
2. **Given** a project is open, **when** the person selects a range, **then** the actions that apply to that range are visible at the selection, not in a distant toolbar.

### User story 3 — the agent's results are visible (P2)

An agent asked for "a darker intro" produces something the person can hear, see, and undo, in the page.

**Why this priority**: the frame chat is now the agent's home; if its work is invisible, the studio is no more agentic than a chat window beside a DAW.

**Independent test**: from a chat message, a tool call changes the open project, the page shows the change, and one undo restores the previous state.

**Acceptance**

1. **Given** a project is open, **when** a tool changes it, **then** the page reflects the change without a reload.
2. **Given** a tool's result, **then** the chat renders a card naming the project and offering Open and Play.

## Requirements

- **FR-001**: `specs/` holds one folder per milestone; `ROADMAP.md` is the only status table.
- **FR-002**: The ledger's open items are grouped by area (engine, page, agent, build, docs) and carry a severity (P0 blocks a release, P1 slows a person, P2 polish).
- **FR-003**: Every UI change in this milestone has a design artifact under `design/`, and the artifact names the screen it replaces.
- **FR-004**: No debt item is closed without its proof recorded in `tasks.md`.

## Out of scope

- New musical features: those are milestones 002–013 and are only referenced here.
- Rewriting the Vue interface into another framework; the design artifact may propose structure, not a port.

## Success criteria

- The ledger has no P0 items at a release.
- The home page offers a working first action with no engine installed (proved by a screenshot).
- The design artifact for this round is reviewed and its P0/P1 proposals are either scheduled into a milestone or explicitly rejected with a reason.
