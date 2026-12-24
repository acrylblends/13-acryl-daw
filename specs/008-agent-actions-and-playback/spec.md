# Feature Specification: Agent actions and playback

**Feature Directory**: `specs/008-agent-actions-and-playback/`  
**Status**: Planned  
**Milestone**: 008

## Objective

The frame's agent can read the studio and change a project's data, but it cannot play, loop, or show its work. Tool results arrive as JSON text; the person then finds the project, opens it, and presses play. The agent is a clerk, not a collaborator.

This milestone gives the agent hands and a voice: playback and loop control, result cards with Open / Play / Undo, slash commands, and a way to analyse what a render sounds like.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Hear what it made (Priority: P1)

The agent can start, stop and loop playback, and say what it is playing.

**Independent test**: With the bar, 'play the chorus twice' starts the transport over the section twice.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Show the result (Priority: P1)

Every write tool answers with a project card in the chat: name, bars, lanes, Open, Play, Undo.

**Independent test**: With the bar, a sketch appears as a card and its Open button navigates the canvas.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Type a command, not a prompt (Priority: P2)

`/sketch`, `/tempo`, `/play`, `/mix` invoke their tools deterministically.

**Independent test**: With the bar, `/tempo 84` sets the tempo without a model round-trip.

### User story 4 — the agent hears the mix (Priority: P2)

The agent renders a section, reads its loudness and spectrum, and reports what changed in words a person can act on.

**Independent test**: With the bar, two renders of the same chorus report a measured difference and the agent names it without being told which is which.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: `daw_play`, `daw_stop`, `daw_loop` act through the door on the open page; they fail with a clear message when no page is open.
- **FR-002**: Write tools return `{kind: 'project', id, name, bars, lanes}` and the chat renders a card.
- **FR-003**: Undo groups an agent's edits into one step per message.
- **FR-004**: Slash commands are declared by the tools plugin and shown in the composer.
- **FR-005**: A `daw_analyse` tool reads the last render's WAV (integrated loudness, true peak, per-band energy over time) and answers with numbers and a sentence, so the agent can compare two sections or two versions.
- **FR-006**: The analysis is the engine's (Python, on the rendered file), not the page's; it works when the page is closed.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.

## Status (0.11.x)

**Shipped:** `daw_analyse` (loudness, clipping, per-second shape, bands), `daw_play` / `daw_stop` through the door, the section tools, `daw_harmony`, `daw_mix` and `daw_section_mix`, `daw_sketch` in any scale, tempo and open-editor tools (22 in total). **Shipped since:** `daw_loop` (a section, a span of seconds, the whole project, or off — 0.14.0); the editor notices a project saved elsewhere and offers **Reload it / Keep my changes** (0.14.6); **Reload it** keeps the version you had as one undo step, so Undo restores your copy and Save restores it on the server (0.14.7). **Hook mode (0.15.2):** `daw_sketch { hook: true, contour, motif, rhythm }` writes a monophonic, rhythm-locked hook (deterministic, no engine) in the same project. **Hook lab (0.15.4):** with `lyric`, the syllables set the rhythm (one note each), `seed` makes a take recallable and `take` 1–4 offers four contour/rhythm takes — ported from ACRYL Composer's `hooks.js`. **Transpose (0.15.9):** `daw_transpose { project, semitones, lane? }` and the piano roll's −12/−1/+1/+12 buttons; the note count is 24 — 0.18.3 brings it to 31 with the harmony tools (`daw_chord`, `daw_identify`, `daw_scales_for`, `daw_keys`, `daw_mood`, `daw_pack`, `daw_progression`). **Slash commands (FR-004, 0.15.1):** `plugins/daw-commands` registers `/daw-open`, `/daw-play` and `/daw-stop` on the host's command registry. **Open:** Open/Play/Undo **result cards** (the chat renderer is the frame's); undo grouping is one step per noticed external save rather than per chat message.
