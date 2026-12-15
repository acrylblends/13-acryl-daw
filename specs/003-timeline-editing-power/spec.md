# Feature Specification: Timeline editing power

**Feature Directory**: `specs/003-timeline-editing-power/`  
**Status**: Planned  
**Milestone**: 003

## Objective

The editor can cut, trim, duplicate and erase. It cannot comp a take, quantize audio, follow a tempo map or draw automation. Those are the moves a person makes on the third pass, and their absence is what sends work to another DAW.

This milestone makes the timeline trustworthy for real editing: takes and comping, quantize, a tempo map, automation lanes and ripple edits.

## Who benefits and why

- **Composers** get a studio that behaves like the tool they already know.
- **The maintainer** gets a slice small enough to finish and prove.
- **Agents** get a surface whose state is legible and whose actions are reversible.

## User stories

### User story 1 — Comp two takes (Priority: P1)

Two audio takes on one lane, cut and crossfaded, auditioned together.

**Independent test**: With the bar, a comp of two takes plays as one lane and exports identically.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 2 — Quantize what is already there (Priority: P1)

Audio and MIDI snap to the grid with strength and swing, previewed before applying.

**Independent test**: With the bar, a sloppy drum loop quantized at 80% stays human but lands on the beat.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

### User story 3 — Automate a parameter (Priority: P2)

A lane for volume, pan, filter or send, drawn with the mouse, heard immediately.

**Independent test**: With the bar, a volume ride is visible, editable and rendered in the export.

**Acceptance**

1. **Given** the studio as it is, **when** the flow is used as described, **then** it behaves as the story says and survives a reload.
2. **Given** the same flow, **when** something fails (no engine, no model), **then** the interface names the missing thing and the one action that fixes it.

## Requirements

- **FR-001**: - **FR-001**: A take is a clip variant on a lane; comping cuts between them with equal-power crossfades.
- **FR-002**: - **FR-002**: Quantize is non-destructive (a clip-level offset, not a rewrite of the source) and undoable.
- **FR-003**: - **FR-003**: A tempo map replaces the single BPM: tempo points, constant or ramped, and the grid follows.
- **FR-004**: - **FR-004**: Automation lanes are per-parameter, sample-accurate in the offline render, and visible in the mixer.
- **FR-005**: - **FR-005**: Ripple edit (delete time) is available on a section or a selection.
- **FR-006**: Write mode holds at most seven controls at rest; the rest live in Mix or behind one "More" per area, remembered per person.

## Out of scope

- Features owned by other milestones; cross-references only.
- A rewrite of the Vue interface or the engine.

## Success criteria

- The stories above are demonstrated in the running app, with a screenshot or a test for each.
- The milestone is marked done in `specs/ROADMAP.md` with the version it shipped in.
